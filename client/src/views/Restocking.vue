<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget and we'll recommend which items to restock based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading demand data...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget slider -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
          <span class="budget-display">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="slider-row">
          <span class="slider-label">$1,000</span>
          <input
            type="range"
            class="budget-slider"
            :min="1000"
            :max="200000"
            :step="1000"
            v-model.number="budget"
          />
          <span class="slider-label">$200,000</span>
        </div>
        <div class="budget-bar-wrap">
          <div class="budget-bar">
            <div
              class="budget-used"
              :class="{ 'over-budget': totalCost > budget }"
              :style="{ width: Math.min(100, (totalCost / budget) * 100) + '%' }"
            ></div>
          </div>
          <div class="budget-meta">
            <span :class="{ 'text-danger': totalCost > budget }">
              Used: ${{ totalCost.toLocaleString() }}
            </span>
            <span>Remaining: ${{ Math.max(0, budget - totalCost).toLocaleString() }}</span>
          </div>
        </div>
      </div>

      <!-- Recommendations -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ selectedItems.length }} items fit within budget)</h3>
          <span v-if="skippedItems.length" class="skipped-note">
            {{ skippedItems.length }} item{{ skippedItems.length > 1 ? 's' : '' }} exceed remaining budget
          </span>
        </div>

        <div v-if="selectedItems.length === 0" class="empty-state">
          No items fit within the current budget. Increase the slider to see recommendations.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>SKU</th>
                <th>On Hand</th>
                <th>Forecasted Demand</th>
                <th>Restock Qty</th>
                <th>Unit Cost</th>
                <th>Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in selectedItems" :key="item.item_sku">
                <td><strong>{{ item.item_name }}</strong></td>
                <td><code class="sku">{{ item.item_sku }}</code></td>
                <td>{{ item.quantity_on_hand.toLocaleString() }}</td>
                <td>
                  {{ item.forecasted_demand.toLocaleString() }}
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td><strong>{{ item.restock_quantity.toLocaleString() }}</strong></td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>${{ item.estimated_cost.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="total-row">
                <td colspan="6" class="total-label">Total Order Cost</td>
                <td><strong>${{ totalCost.toLocaleString() }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Items that don't fit -->
      <div v-if="skippedItems.length" class="card skipped-card">
        <div class="card-header">
          <h3 class="card-title">Items Outside Budget</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>SKU</th>
                <th>Restock Qty</th>
                <th>Estimated Cost</th>
                <th>Budget Needed</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in skippedItems" :key="item.item_sku">
                <td>{{ item.item_name }}</td>
                <td><code class="sku">{{ item.item_sku }}</code></td>
                <td>{{ item.restock_quantity.toLocaleString() }}</td>
                <td class="text-danger">${{ item.estimated_cost.toLocaleString() }}</td>
                <td class="text-muted">+${{ Math.max(0, item.estimated_cost - remainingAfterSelected).toLocaleString() }} more needed</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Place order -->
      <div class="place-order-bar">
        <div v-if="orderSuccess" class="success-banner">
          Order submitted successfully! Check the Orders tab for delivery details.
        </div>
        <button
          v-else
          class="btn-place-order"
          :disabled="selectedItems.length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Submitting...' : `Place Order — $${totalCost.toLocaleString()}` }}
        </button>
        <p v-if="orderError" class="order-error">{{ orderError }}</p>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const demandItems = ref([])
    const budget = ref(50000)
    const submitting = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)

    const loadDemand = async () => {
      try {
        loading.value = true
        // Only items that actually need restocking (restock_quantity > 0)
        const all = await api.getRestockingDemand()
        demandItems.value = all.filter(i => i.restock_quantity > 0)
      } catch (err) {
        error.value = 'Failed to load demand data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Greedy selection: highest forecasted demand first, include items that fit within budget
    const selectedItems = computed(() => {
      let remaining = budget.value
      const result = []
      for (const item of demandItems.value) {
        if (item.estimated_cost <= remaining) {
          result.push(item)
          remaining -= item.estimated_cost
        }
      }
      return result
    })

    const skippedItems = computed(() => {
      const selectedSkus = new Set(selectedItems.value.map(i => i.item_sku))
      return demandItems.value.filter(i => !selectedSkus.has(i.item_sku))
    })

    const totalCost = computed(() =>
      selectedItems.value.reduce((sum, i) => sum + i.estimated_cost, 0)
    )

    const remainingAfterSelected = computed(() => budget.value - totalCost.value)

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return
      submitting.value = true
      orderError.value = null
      try {
        const items = selectedItems.value.map(i => ({
          item_sku: i.item_sku,
          item_name: i.item_name,
          quantity: i.restock_quantity,
          unit_cost: i.unit_cost,
          total_cost: i.estimated_cost
        }))
        await api.submitRestockingOrder(items, totalCost.value)
        orderSuccess.value = true
      } catch (err) {
        orderError.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    // Reset success state when budget changes so user can place another order
    watch(budget, () => {
      orderSuccess.value = false
      orderError.value = null
    })

    onMounted(loadDemand)

    return {
      loading,
      error,
      budget,
      selectedItems,
      skippedItems,
      totalCost,
      remainingAfterSelected,
      submitting,
      orderSuccess,
      orderError,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card .card-header {
  align-items: baseline;
}

.budget-display {
  font-size: 1.75rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.02em;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin: 0.75rem 0;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  white-space: nowrap;
}

.budget-slider {
  flex: 1;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-bar-wrap { margin-top: 0.5rem; }

.budget-bar {
  height: 8px;
  background: #e2e8f0;
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 0.5rem;
}

.budget-used {
  height: 100%;
  background: #2563eb;
  border-radius: 999px;
  transition: width 0.2s ease;
}

.budget-used.over-budget { background: #dc2626; }

.budget-meta {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
}

.text-danger { color: #dc2626; font-weight: 600; }
.text-muted  { color: #94a3b8; }

.skipped-note {
  font-size: 0.813rem;
  color: #94a3b8;
}

.sku {
  background: #f1f5f9;
  color: #475569;
  padding: 0.1rem 0.4rem;
  border-radius: 4px;
  font-size: 0.8rem;
  font-family: "SFMono-Regular", Consolas, monospace;
}

.empty-state {
  padding: 2.5rem;
  text-align: center;
  color: #94a3b8;
  font-size: 0.938rem;
}

tfoot .total-row td {
  background: #f8fafc;
  font-size: 0.938rem;
  padding: 0.75rem;
}

.total-label {
  text-align: right;
  color: #475569;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  font-size: 0.75rem;
}

.skipped-card { opacity: 0.75; }

.place-order-bar {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.btn-place-order {
  background: #2563eb;
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 0.75rem 2rem;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s ease;
}

.btn-place-order:hover:not(:disabled) { background: #1d4ed8; }

.btn-place-order:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 0.75rem 1.5rem;
  font-weight: 600;
  font-size: 0.938rem;
}

.order-error {
  color: #dc2626;
  font-size: 0.875rem;
}
</style>
