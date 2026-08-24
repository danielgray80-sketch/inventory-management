<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Demand-driven restocking recommendations, prioritized by highest forecasted demand</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Restocking Budget</h3>
          <div class="budget-value">{{ formatCurrency(budget) }}</div>
        </div>
        <input
          v-model.number="budget"
          type="range"
          min="0"
          max="25000"
          step="100"
          class="budget-slider"
          aria-label="Restocking budget"
        />
        <div class="budget-range-labels">
          <span>$0</span>
          <span>$25,000</span>
        </div>
      </div>

      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">Recommended Items</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card" :class="budgetExceeded ? 'danger' : 'success'">
          <div class="stat-label">Total Recommended Spend</div>
          <div class="stat-value">{{ formatCurrency(totalCost) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">{{ formatCurrency(remainingBudget) }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommendations ({{ recommendations.length }})</h3>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No restocking recommendations for the current budget and filters. Try increasing the budget or adjusting filters.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Current Stock</th>
                <th>Forecasted Demand</th>
                <th>Recommended Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="rec in recommendations" :key="rec.sku">
                <td><strong>{{ rec.sku }}</strong></td>
                <td>{{ rec.name }}</td>
                <td>{{ rec.current_qty }}</td>
                <td><strong>{{ rec.forecast_demand }}</strong></td>
                <td>{{ rec.recommended_qty }}</td>
                <td>{{ formatCurrency(rec.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(rec.total_cost) }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="totals-row">
                <td colspan="6" class="total-label">Total Recommended Spend</td>
                <td><strong>{{ formatCurrency(totalCost) }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>

        <div class="order-actions">
          <div v-if="submitMessage" :class="['submit-message', submitStatus]">
            {{ submitMessage }}
          </div>
          <button
            class="place-order-btn"
            :disabled="!canPlaceOrder"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, watch, computed } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'
import { formatCurrency as formatCurrencyUtil } from '../utils/currency'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const allInventory = ref([])

    const budget = ref(10000)

    const submitting = ref(false)
    const submitStatus = ref(null)
    const submitMessage = ref('')

    // Use shared filters (inventory only supports warehouse/category, not month)
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const formatCurrency = (amount) => formatCurrencyUtil(amount, currentCurrency.value)

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()

        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({
            warehouse: filters.warehouse,
            category: filters.category
          })
        ])

        allForecasts.value = forecastsData
        allInventory.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Watch for filter changes and reload data
    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    // Build recommendations: highest forecasted demand first, greedily
    // filled to fit within the available budget. Only items with a
    // shortfall (forecasted demand exceeds current stock) are considered,
    // and only items present in both inventory and demand forecast data
    // are eligible (mock data currently only overlaps on a subset of SKUs).
    const recommendations = computed(() => {
      const inventoryBySku = new Map(allInventory.value.map(item => [item.sku, item]))

      const candidates = allForecasts.value
        .map(forecast => {
          const inventoryItem = inventoryBySku.get(forecast.item_sku)
          if (!inventoryItem) return null

          const neededQty = forecast.forecasted_demand - inventoryItem.quantity_on_hand
          if (neededQty <= 0) return null

          return {
            sku: forecast.item_sku,
            name: forecast.item_name,
            current_qty: inventoryItem.quantity_on_hand,
            forecast_demand: forecast.forecasted_demand,
            needed_qty: neededQty,
            unit_cost: inventoryItem.unit_cost,
            category: inventoryItem.category,
            warehouse: inventoryItem.warehouse
          }
        })
        .filter(Boolean)
        // Highest demand forecast first
        .sort((a, b) => b.forecast_demand - a.forecast_demand)

      const result = []
      let remainingBudget = budget.value

      for (const candidate of candidates) {
        if (remainingBudget <= 0) break

        const fullCost = candidate.needed_qty * candidate.unit_cost
        const recommendedQty = fullCost <= remainingBudget
          ? candidate.needed_qty
          : Math.floor(remainingBudget / candidate.unit_cost)

        if (recommendedQty <= 0) continue

        const totalCost = recommendedQty * candidate.unit_cost
        remainingBudget -= totalCost

        result.push({
          sku: candidate.sku,
          name: candidate.name,
          current_qty: candidate.current_qty,
          forecast_demand: candidate.forecast_demand,
          recommended_qty: recommendedQty,
          unit_cost: candidate.unit_cost,
          total_cost: totalCost,
          category: candidate.category,
          warehouse: candidate.warehouse
        })
      }

      return result
    })

    const totalCost = computed(() => {
      return recommendations.value.reduce((sum, rec) => sum + rec.total_cost, 0)
    })

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const budgetExceeded = computed(() => totalCost.value > budget.value)

    const canPlaceOrder = computed(() => {
      return recommendations.value.length > 0 && !budgetExceeded.value && !submitting.value
    })

    // Clear any previous submit message when inputs change
    watch([budget, recommendations], () => {
      submitStatus.value = null
      submitMessage.value = ''
    })

    const placeOrder = async () => {
      if (!canPlaceOrder.value) return

      submitting.value = true
      submitStatus.value = null
      submitMessage.value = ''

      try {
        await api.submitRestockingOrder({
          total_budget: budget.value,
          total_cost: totalCost.value,
          items: recommendations.value.map(rec => ({
            sku: rec.sku,
            name: rec.name,
            recommended_qty: rec.recommended_qty,
            unit_cost: rec.unit_cost,
            total_cost: rec.total_cost,
            warehouse: rec.warehouse,
            category: rec.category
          }))
        })
        submitStatus.value = 'success'
        submitMessage.value = 'Restocking order submitted successfully.'
      } catch (err) {
        submitStatus.value = 'error'
        submitMessage.value = 'Failed to submit restocking order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      budget,
      recommendations,
      totalCost,
      remainingBudget,
      budgetExceeded,
      canPlaceOrder,
      submitting,
      submitStatus,
      submitMessage,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card {
  display: flex;
  flex-direction: column;
}

.budget-card .card-header {
  border-bottom: none;
  margin-bottom: 0.75rem;
  padding-bottom: 0;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  border-radius: 999px;
  background: #e2e8f0;
  outline: none;
  appearance: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 3px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 3px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.813rem;
  color: #64748b;
}

.empty-state {
  padding: 2.5rem 1.5rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.totals-row td {
  border-top: 2px solid #e2e8f0;
  background: #f8fafc;
}

.total-label {
  text-align: right;
  font-weight: 600;
  color: #475569;
}

.order-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 1rem;
  padding: 1rem 0 0.25rem;
}

.submit-message {
  font-size: 0.875rem;
  font-weight: 500;
}

.submit-message.success {
  color: #059669;
}

.submit-message.error {
  color: #dc2626;
}

.place-order-btn {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}
</style>
