<template>
  <div v-if="isOpen" class="quiz-backdrop" @click.self="closeQuiz">
    <div class="quiz-card">
      <!-- Верхня панель -->
      <div class="quiz-top">
        <button
          v-if="step > 1 && step <= 6"
          class="quiz-back"
          @click="step--"
          type="button"
        >
          ← Назад
        </button>
        <div v-else></div>

        <button class="quiz-close" @click="closeQuiz" type="button" aria-label="Закрити">
          ✕
        </button>
      </div>

      <!-- Прогрес -->
      <div v-if="step <= 6" class="quiz-progress-wrap">
        <div class="quiz-progress-bar">
          <div class="quiz-progress-fill" :style="{ width: (step / 6) * 100 + '%' }"></div>
        </div>
        <span class="quiz-step-label">Крок {{ step }} з 6</span>
      </div>

      <!-- КРОК 1: Об'єкт + площа -->
      <div v-if="step === 1" class="quiz-body">
        <h2 class="quiz-title">Що за об'єкт і яка площа?</h2>
        <p class="quiz-hint">Орієнтовно, точніше порахуємо за планом</p>

        <div class="quiz-group-label">Об'єкт</div>
        <div class="quiz-options">
          <button
            v-for="item in objectTypes"
            :key="item"
            type="button"
            class="quiz-btn"
            :class="{ active: answers.objectType === item }"
            @click="answers.objectType = item; checkStep1AutoNext()"
          >
            {{ item }}
          </button>
        </div>

        <div class="quiz-group-label" style="margin-top: 14px;">Площа</div>
        <div class="quiz-options quiz-options-grid">
          <button
            v-for="item in areaTypes"
            :key="item"
            type="button"
            class="quiz-btn"
            :class="{ active: answers.area === item }"
            @click="answers.area = item; checkStep1AutoNext()"
          >
            {{ item }}
          </button>
        </div>
      </div>

      <!-- КРОК 2: Етап ремонту -->
      <div v-else-if="step === 2" class="quiz-body">
        <h2 class="quiz-title">На якому етапі ремонт?</h2>
        <p class="quiz-hint">Це визначає, що закласти зараз, а що можна докупити пізніше</p>

        <div class="quiz-options">
          <button
            v-for="item in stages"
            :key="item"
            type="button"
            class="quiz-btn"
            :class="{ active: answers.stage === item }"
            @click="selectSingle('stage', item)"
          >
            {{ item }}
          </button>
        </div>
      </div>

      <!-- КРОК 3: Множинний вибір -->
      <div v-else-if="step === 3" class="quiz-body">
        <h2 class="quiz-title">Що потрібно підібрати?</h2>
        <p class="quiz-hint">Можна обрати кілька варіантів</p>

        <div class="quiz-options">
          <button
            v-for="item in needsList"
            :key="item"
            type="button"
            class="quiz-btn quiz-btn-check"
            :class="{ active: answers.needs.includes(item) }"
            @click="toggleNeed(item)"
          >
            <span class="check-box">{{ answers.needs.includes(item) ? '✓' : '' }}</span>
            <span>{{ item }}</span>
          </button>
        </div>

        <button
          type="button"
          class="quiz-submit-btn"
          :disabled="answers.needs.length === 0"
          @click="step = 4"
        >
          Далі
        </button>
      </div>

      <!-- КРОК 4: Хто обирає -->
      <div v-else-if="step === 4" class="quiz-body">
        <h2 class="quiz-title">Хто обирає світло?</h2>
        <p class="quiz-hint">Щоб розуміти, кому зручніше надіслати схему</p>

        <div class="quiz-options">
          <button
            v-for="item in decisionMakers"
            :key="item"
            type="button"
            class="quiz-btn"
            :class="{ active: answers.decisionMaker === item }"
            @click="selectSingle('decisionMaker', item)"
          >
            {{ item }}
          </button>
        </div>
      </div>

      <!-- КРОК 5: Бюджет -->
      <div v-else-if="step === 5" class="quiz-body">
        <h2 class="quiz-title">Орієнтовний бюджет на світло й розетки?</h2>
        <p class="quiz-hint">Так ми одразу запропонуємо реалістичні варіанти. Це не зобов'язує</p>

        <div class="quiz-options">
          <button
            v-for="item in budgets"
            :key="item"
            type="button"
            class="quiz-btn"
            :class="{ active: answers.budget === item }"
            @click="selectSingle('budget', item)"
          >
            {{ item }}
          </button>
        </div>
      </div>

      <!-- КРОК 6: Контакти -->
      <div v-else-if="step === 6" class="quiz-body">
        <h2 class="quiz-title">Куди надіслати схему?</h2>
        <p class="quiz-hint">Залиште контакти для зв'язку</p>

        <form @submit.prevent="submitQuiz" class="quiz-form">
          <div class="quiz-field">
            <label>Ім'я</label>
            <input v-model="answers.name" type="text" placeholder="Ваше ім'я" required />
          </div>

          <div class="quiz-field">
            <label>Телефон</label>
            <input v-model="answers.phone" type="tel" placeholder="+380 __ ___ __ __" required />
          </div>

          <div class="quiz-field">
            <label>Як зручніше зв'язатися?</label>
            <div class="quiz-pills">
              <button
                v-for="m in contactMethods"
                :key="m"
                type="button"
                class="pill-btn"
                :class="{ active: answers.contactMethod === m }"
                @click="answers.contactMethod = m"
              >
                {{ m }}
              </button>
            </div>
          </div>

          <div class="quiz-field">
            <label>Коли зручно? (необов'язково)</label>
            <div class="quiz-pills">
              <button
                v-for="t in timeSlots"
                :key="t"
                type="button"
                class="pill-btn"
                :class="{ active: answers.bestTime === t }"
                @click="answers.bestTime = answers.bestTime === t ? '' : t"
              >
                {{ t }}
              </button>
            </div>
          </div>

          <button type="submit" class="quiz-submit-btn" :disabled="isSending">
            {{ isSending ? 'Відправка...' : 'Отримати схему за 24 години' }}
          </button>
          <p class="quiz-privacy">Безкоштовно. Контакти не передаємо третім особам</p>
        </form>
      </div>

      <!-- ФІНАЛЬНИЙ ЕКРАН -->
      <div v-else-if="step === 7" class="quiz-body quiz-done">
        <div class="done-icon">✓</div>
        <h2 class="quiz-title">Дякуємо, {{ answers.name || 'друже' }}!</h2>
        <p class="quiz-done-text">
          Ми напишемо вам у {{ answers.contactMethod }} протягом години в робочий час.
          Щоб підготувати схему, надішліть нам план або фото кімнат.
        </p>

        <div class="quiz-done-actions">
          <a
            href="https://t.me/chandelier_manager"
            target="_blank"
            rel="noopener noreferrer"
            class="quiz-submit-btn quiz-tg-btn"
          >
            Надіслати план у Telegram
          </a>
          <button type="button" class="quiz-btn quiz-btn-center" @click="closeQuiz">
            Переглянути каталог
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const props = defineProps({
  isOpen: { type: Boolean, default: false },
  refCode: { type: String, default: '' }
})

const emit = defineEmits(['close'])

const step = ref(1)
const isSending = ref(false)

const objectTypes = [
  'Квартира в новобудові',
  'Квартира вторинка',
  'Приватний будинок',
  'Комерційне приміщення'
]

const areaTypes = ['до 40 м²', '40–70 м²', '70–120 м²', '120+ м²', 'Не знаю']

const stages = [
  'Ще не починали (голі стіни)',
  'Чорнова електрика й сантехніка',
  'Штукатурка, стяжка',
  'Чистова, вже обираю світло'
]

const needsList = [
  'Освітлення (люстри, точки, треки)',
  'Розетки й вимикачі',
  'Кабель і електрика',
  'Чистова сантехніка',
  'Не знаю, допоможіть вирішити'
]

const decisionMakers = [
  'Я сам(а)',
  'Разом із дружиною/чоловіком',
  'Дизайнер',
  'Бригада чи прораб'
]

const budgets = [
  'До 15 000 ₴',
  '15–30 000 ₴',
  '30–50 000 ₴',
  'Понад 50 000 ₴',
  'Ще не визначився'
]

const contactMethods = ['Telegram', 'Viber', 'Телефонуйте']
const timeSlots = ['Ранок', 'День', 'Вечір']

const answers = reactive({
  objectType: '',
  area: '',
  stage: '',
  needs: [],
  decisionMaker: '',
  budget: '',
  name: '',
  phone: '+380',
  contactMethod: 'Telegram',
  bestTime: ''
})

const checkStep1AutoNext = () => {
  if (answers.objectType && answers.area) {
    setTimeout(() => { step.value = 2 }, 150)
  }
}

const selectSingle = (key, value) => {
  answers[key] = value
  setTimeout(() => { step.value++ }, 150)
}

const toggleNeed = (item) => {
  const idx = answers.needs.indexOf(item)
  if (idx > -1) {
    answers.needs.splice(idx, 1)
  } else {
    answers.needs.push(item)
  }
}

const closeQuiz = () => {
  emit('close')
}

const submitQuiz = async () => {
  isSending.value = true

  const messageText = [
    `Нова заявка з квізу`,
    props.refCode ? `Партнер (ref): ${props.refCode}` : `Партнер (ref): прямий захід`,
    `Об'єкт: ${answers.objectType}, ${answers.area}`,
    `Етап: ${answers.stage}`,
    `Потрібно: ${answers.needs.join(', ')}`,
    `Обирає: ${answers.decisionMaker}`,
    `Бюджет: ${answers.budget}`,
    `Ім'я: ${answers.name}`,
    `Телефон: ${answers.phone}`,
    `Зв'язок: ${answers.contactMethod}${answers.bestTime ? ', ' + answers.bestTime : ''}`
  ].join('\n')

  try {
    const res = await fetch('https://api.web3forms.com/submit', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
      body: JSON.stringify({
        access_key: '8ca1b102-ef72-409f-b7a7-5ea97c7873ea',
        subject: `Нова заявка з квізу${props.refCode ? ' (' + props.refCode + ')' : ''}`,
        from_name: 'Квіз сайту',
        message: messageText,
        ref: props.refCode || 'direct',
        name: answers.name,
        phone: answers.phone
      })
    })
    const result = await res.json()
    if (result.success) {
      step.value = 7
    } else {
      alert('Помилка відправки: ' + result.message)
    }
  } catch (err) {
    console.error(err)
    alert('Не вдалося з’єднатися з сервером.')
  } finally {
    isSending.value = false
  }
}
</script>

<style scoped>
.quiz-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.65);
  backdrop-filter: blur(4px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
  padding: 12px;
}

.quiz-card {
  --q-bg: #ffffff;
  --q-surface: #f4f4f6;
  --q-surface-hover: #eaeaef;
  --q-border: #d4d4d8;
  --q-text: #111113;
  --q-muted: #52525b;
  --q-accent: #2563eb;
  --q-accent-soft: rgba(37, 99, 235, 0.12);
  --q-primary-btn-bg: #111113;
  --q-primary-btn-text: #ffffff;

  background: var(--q-bg);
  color: var(--q-text);
  width: 100%;
  max-width: 520px;
  max-height: 92vh;
  overflow-y: auto;
  border-radius: 16px;
  border: 1px solid var(--q-border);
  padding: 20px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
  box-sizing: border-box;
  transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
}

/* Системна темна тема */
@media (prefers-color-scheme: dark) {
  .quiz-card {
    --q-bg: #141416;
    --q-surface: #1f1f23;
    --q-surface-hover: #25252b;
    --q-border: #323238;
    --q-text: #f5f5f7;
    --q-muted: #a1a1aa;
    --q-accent: #3b82f6;
    --q-accent-soft: rgba(59, 130, 246, 0.18);
    --q-primary-btn-bg: #ffffff;
    --q-primary-btn-text: #111113;
  }
}

/* Ручний перемикач теми на html / body */
:global(html.dark) .quiz-card,
:global(body.dark) .quiz-card,
:global(html[data-theme='dark']) .quiz-card,
:global(body[data-theme='dark']) .quiz-card {
  --q-bg: #141416;
  --q-surface: #1f1f23;
  --q-surface-hover: #25252b;
  --q-border: #323238;
  --q-text: #f5f5f7;
  --q-muted: #a1a1aa;
  --q-accent: #3b82f6;
  --q-accent-soft: rgba(59, 130, 246, 0.18);
  --q-primary-btn-bg: #ffffff;
  --q-primary-btn-text: #111113;
}

:global(html.light) .quiz-card,
:global(body.light) .quiz-card,
:global(html[data-theme='light']) .quiz-card,
:global(body[data-theme='light']) .quiz-card {
  --q-bg: #ffffff;
  --q-surface: #f4f4f6;
  --q-surface-hover: #eaeaef;
  --q-border: #d4d4d8;
  --q-text: #111113;
  --q-muted: #52525b;
  --q-accent: #2563eb;
  --q-accent-soft: rgba(37, 99, 235, 0.12);
  --q-primary-btn-bg: #111113;
  --q-primary-btn-text: #ffffff;
}

.quiz-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}

.quiz-back,
.quiz-close {
  background: transparent;
  border: none;
  color: var(--q-muted);
  font-size: 14px;
  cursor: pointer;
  padding: 4px 6px;
}
.quiz-back:hover,
.quiz-close:hover {
  color: var(--q-text);
}

.quiz-progress-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}
.quiz-progress-bar {
  flex: 1;
  height: 6px;
  background: var(--q-surface);
  border-radius: 99px;
  overflow: hidden;
}
.quiz-progress-fill {
  height: 100%;
  background: var(--q-accent);
  transition: width 0.25s ease;
}
.quiz-step-label {
  font-size: 12px;
  color: var(--q-muted);
  white-space: nowrap;
}

.quiz-title {
  font-size: 20px;
  font-weight: 700;
  margin: 0 0 6px;
  color: var(--q-text);
}
.quiz-hint {
  font-size: 13px;
  color: var(--q-muted);
  margin: 0 0 18px;
}

.quiz-group-label {
  font-size: 12px;
  color: var(--q-muted);
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

.quiz-options {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.quiz-options-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px;
}

.quiz-btn {
  width: 100%;
  min-height: 54px;
  padding: 12px 16px;
  background: var(--q-surface);
  color: var(--q-text);
  border: 1px solid var(--q-border);
  border-radius: 12px;
  font-size: 14px;
  font-weight: 500;
  text-align: left;
  cursor: pointer;
  transition: border-color 0.2s, background-color 0.2s;
}
.quiz-btn:hover {
  border-color: var(--q-accent);
  background: var(--q-surface-hover);
}
.quiz-btn.active {
  border-color: var(--q-accent);
  background: var(--q-accent-soft);
  color: var(--q-text);
}

.quiz-btn-center {
  text-align: center;
}

.quiz-btn-check {
  display: flex;
  align-items: center;
  gap: 10px;
}
.check-box {
  width: 20px;
  height: 20px;
  border: 1px solid var(--q-border);
  border-radius: 6px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  flex-shrink: 0;
}
.quiz-btn-check.active .check-box {
  background: var(--q-accent);
  border-color: var(--q-accent);
  color: #ffffff;
}

.quiz-form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.quiz-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.quiz-field label {
  font-size: 13px;
  color: var(--q-text);
}
.quiz-field input {
  background: var(--q-surface);
  border: 1px solid var(--q-border);
  color: var(--q-text);
  padding: 12px 14px;
  border-radius: 10px;
  font-size: 15px;
  outline: none;
}
.quiz-field input:focus {
  border-color: var(--q-accent);
}

.quiz-pills {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}
.pill-btn {
  flex: 1;
  min-width: 90px;
  padding: 10px;
  background: var(--q-surface);
  border: 1px solid var(--q-border);
  color: var(--q-text);
  border-radius: 10px;
  font-size: 13px;
  cursor: pointer;
}
.pill-btn.active {
  background: var(--q-accent-soft);
  border-color: var(--q-accent);
  color: var(--q-text);
}

.quiz-submit-btn {
  width: 100%;
  min-height: 52px;
  margin-top: 14px;
  background: var(--q-primary-btn-bg);
  color: var(--q-primary-btn-text);
  border: none;
  border-radius: 12px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}
.quiz-submit-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
.quiz-tg-btn {
  background: #24a1de;
  color: #ffffff;
}

.quiz-privacy {
  font-size: 12px;
  color: var(--q-muted);
  text-align: center;
  margin: 0;
}

.quiz-done {
  text-align: center;
  padding: 12px 0;
}
.done-icon {
  width: 52px;
  height: 52px;
  margin: 0 auto 14px;
  border-radius: 50%;
  background: rgba(34, 197, 94, 0.18);
  color: #22c55e;
  font-size: 26px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.quiz-done-text {
  font-size: 14px;
  color: var(--q-muted);
  line-height: 1.5;
  margin: 0 0 18px;
}
.quiz-done-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

@media (max-width: 520px) {
  .quiz-backdrop {
    padding: 0;
    align-items: stretch;
  }
  .quiz-card {
    max-width: 100%;
    max-height: 100vh;
    height: 100vh;
    border-radius: 0;
    border: none;
  }
}
</style>
