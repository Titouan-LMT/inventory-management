<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div class="card budget-card">
      <div class="budget-row">
        <label class="budget-label" for="budget-slider">{{ t('restocking.budgetLabel') }}</label>
        <div class="budget-inputs">
          <input
            id="budget-slider"
            type="range"
            min="0"
            max="20000"
            step="100"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="budget-amount">
            <span class="currency-symbol">{{ currencySymbol }}</span>
            <input type="number" min="0" step="100" v-model.number="budget" class="budget-number" />
          </div>
        </div>
      </div>
      <p class="budget-hint">{{ t('restocking.budgetHint') }}</p>
    </div>

    <div v-if="loadingRecommendations" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="recommendationsError" class="error">{{ recommendationsError }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.budgetUsed') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ recommendations.total_cost.toLocaleString() }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.budgetRemaining') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ recommendations.remaining_budget.toLocaleString() }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.itemsRecommended') }}</div>
          <div class="stat-value">{{ recommendations.items.length }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedItems') }}</h3>
        </div>

        <div v-if="recommendations.items.length === 0" class="loading">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.currentDemand') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.suggestedQuantity') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineTotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations.items" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td><span :class="['badge', item.trend]">{{ t(`trends.${item.trend}`) }}</span></td>
                <td>{{ item.current_demand }}</td>
                <td>{{ item.forecasted_demand }}</td>
                <td>{{ item.suggested_quantity }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>{{ currencySymbol }}{{ item.line_total.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="place-order-row">
          <button
            class="place-order-btn"
            :disabled="recommendations.items.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? t('restocking.placingOrder') : t('restocking.placeOrder') }}
          </button>
          <span v-if="submitSuccess" class="submit-success">{{ t('restocking.orderPlaced') }}</span>
          <span v-if="submitError" class="submit-error">{{ submitError }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, computed, watch } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const budget = ref(5000)
    const recommendations = ref({ budget: 0, total_cost: 0, remaining_budget: 0, items: [] })
    const loadingRecommendations = ref(true)
    const recommendationsError = ref(null)

    const submitting = ref(false)
    const submitError = ref(null)
    const submitSuccess = ref(false)

    const loadRecommendations = async () => {
      try {
        loadingRecommendations.value = true
        recommendationsError.value = null
        recommendations.value = await api.getRestockingRecommendations(budget.value)
      } catch (err) {
        recommendationsError.value = 'Failed to load recommendations: ' + err.message
      } finally {
        loadingRecommendations.value = false
      }
    }

    // Simple inline debounce so dragging the slider doesn't fire a request per pixel
    let debounceTimer = null
    const scheduleLoadRecommendations = () => {
      submitSuccess.value = false
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(loadRecommendations, 400)
    }

    const placeOrder = async () => {
      try {
        submitting.value = true
        submitError.value = null
        submitSuccess.value = false
        const payload = {
          budget: budget.value,
          items: recommendations.value.items.map(item => ({
            item_sku: item.item_sku,
            item_name: item.item_name,
            quantity: item.suggested_quantity,
            unit_cost: item.unit_cost
          }))
        }
        await api.createRestockingOrder(payload)
        submitSuccess.value = true
        await loadRecommendations()
      } catch (err) {
        submitError.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    watch(budget, scheduleLoadRecommendations)

    onMounted(loadRecommendations)

    return {
      t,
      currencySymbol,
      budget,
      recommendations,
      loadingRecommendations,
      recommendationsError,
      submitting,
      submitError,
      submitSuccess,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.budget-row {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.budget-inputs {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex: 1;
  min-width: 260px;
}

.budget-slider {
  flex: 1;
  height: 6px;
  border-radius: 999px;
  background: #e2e8f0;
  appearance: none;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-amount {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  background: #f8fafc;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  padding: 0.4rem 0.75rem;
}

.currency-symbol {
  color: #64748b;
  font-weight: 600;
}

.budget-number {
  width: 100px;
  border: none;
  background: transparent;
  font-size: 0.938rem;
  font-weight: 600;
  color: #0f172a;
  outline: none;
}

.budget-hint {
  color: #94a3b8;
  font-size: 0.813rem;
}

.place-order-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.place-order-btn {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}

.submit-success {
  color: #059669;
  font-weight: 600;
  font-size: 0.875rem;
}

.submit-error {
  color: #dc2626;
  font-weight: 600;
  font-size: 0.875rem;
}
</style>
