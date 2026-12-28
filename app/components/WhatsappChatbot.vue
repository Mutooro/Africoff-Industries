<script setup lang="ts">
import { ref, nextTick, onMounted, onUnmounted } from 'vue'
import { MessageCircle, X, Send, ArrowUpRight } from '@lucide/vue'
import { siteConfig } from '~/data/site'

interface ChatMessage {
  id: number
  sender: 'bot' | 'user'
  text: string
  whatsappText?: string
}

const isOpen = ref(false)
const inputText = ref('')
const messagesEl = ref<HTMLElement | null>(null)
const nextId = ref(2)

const quickPrompts = [
  {
    label: 'Request green samples',
    reply:
      'We dispatch 300g–1kg green coffee sample sets (Bugisu Arabica AA/AB, Rwenzori Natural Drugar, and Natural Uganda Robusta) with cupping scores and moisture analysis via DHL/FedEx.',
    waText: 'Hello AFRICOFF, I would like to request green coffee samples.',
  },
  {
    label: 'Coffee grades & MOQ',
    reply:
      'We export Bugisu Arabica (AA/AB/PB), Rwenzori Natural Drugar (Screen 15+), and Natural Uganda Robusta (Screens 12, 15, 18). Standard MOQ is 1 FCL (~320 x 60kg bags), with consolidated pallets for micro-lots.',
    waText: 'Hello AFRICOFF, I would like details on available coffee grades, pricing, and MOQ.',
  },
  {
    label: 'EUDR polygon data',
    reply:
      'We survey out-grower plots with GPS polygons and check them against satellite data for no deforestation after 31 December 2020, providing the GeoJSON location data your EU due diligence statement needs.',
    waText: 'Hello AFRICOFF, I have a question about your EUDR GeoJSON polygon traceability data.',
  },
  {
    label: 'Join as a farmer',
    reply:
      'Smallholder farmers across Uganda can join our Out-Growers Scheme for agronomy training, Kakiri nursery seedlings, and quality-tiered off-take contracts.',
    waText: 'Hello AFRICOFF, I am a coffee farmer and would like to join the Out-Growers Scheme.',
  },
]

const messages = ref<ChatMessage[]>([
  {
    id: 1,
    sender: 'bot',
    text: 'Hello! Welcome to AFRICOFF Industries. Choose a topic below or type your message to chat with our Kampala trade & farmer desk on WhatsApp.',
  },
])

function whatsappUrl(text: string) {
  const digits = siteConfig.whatsapp.replace(/[^\d]/g, '')
  return `https://wa.me/${digits}?text=${encodeURIComponent(text)}`
}

async function scrollToBottom() {
  await nextTick()
  if (messagesEl.value) {
    messagesEl.value.scrollTop = messagesEl.value.scrollHeight
  }
}

function handleQuickPrompt(prompt: (typeof quickPrompts)[number]) {
  messages.value.push({
    id: nextId.value++,
    sender: 'user',
    text: prompt.label,
  })
  messages.value.push({
    id: nextId.value++,
    sender: 'bot',
    text: prompt.reply,
    whatsappText: prompt.waText,
  })
  scrollToBottom()
}

function sendCustomMessage() {
  const trimmed = inputText.value.trim()
  if (!trimmed) return

  messages.value.push({
    id: nextId.value++,
    sender: 'user',
    text: trimmed,
  })
  inputText.value = ''

  messages.value.push({
    id: nextId.value++,
    sender: 'bot',
    text: 'Thanks for your message. Click below to send this directly to our team on WhatsApp (+256 784 851 072).',
    whatsappText: trimmed,
  })
  scrollToBottom()
}

function togglePanel() {
  isOpen.value = !isOpen.value
  if (isOpen.value) scrollToBottom()
}

function onKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isOpen.value) {
    isOpen.value = false
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <div class="wa-widget">
    <!-- Floating Chat Panel -->
    <Transition name="wa-pop">
      <div
        v-if="isOpen"
        id="whatsapp-chatbot-panel"
        class="wa-panel"
        role="dialog"
        aria-label="AFRICOFF WhatsApp Assistant"
      >
        <div class="wa-header">
          <div class="wa-header-info">
            <span class="wa-online-dot" aria-hidden="true" />
            <div>
              <div class="wa-title">AFRICOFF Trade &amp; Farmer Desk</div>
              <div class="wa-subtitle">WhatsApp · Replies in EAT business hours</div>
            </div>
          </div>
          <button
            type="button"
            class="wa-close"
            aria-label="Close WhatsApp assistant"
            @click="isOpen = false"
          >
            <X :size="18" :stroke-width="2.5" />
          </button>
        </div>

        <div ref="messagesEl" class="wa-messages">
          <div
            v-for="msg in messages"
            :key="msg.id"
            class="wa-msg"
            :class="msg.sender === 'user' ? 'wa-msg-user' : 'wa-msg-bot'"
          >
            <p>{{ msg.text }}</p>
            <a
              v-if="msg.whatsappText"
              :href="whatsappUrl(msg.whatsappText)"
              target="_blank"
              rel="noopener"
              class="wa-handoff-btn"
            >
              <span>Continue on WhatsApp</span>
              <ArrowUpRight :size="14" :stroke-width="2.5" />
            </a>
          </div>

          <div class="wa-quick-list">
            <button
              v-for="item in quickPrompts"
              :key="item.label"
              type="button"
              class="wa-quick-chip"
              @click="handleQuickPrompt(item)"
            >
              {{ item.label }}
            </button>
          </div>
        </div>

        <form class="wa-input-bar" @submit.prevent="sendCustomMessage">
          <input
            v-model="inputText"
            type="text"
            placeholder="Ask about grades, samples, or farming..."
            aria-label="Type your WhatsApp message"
          />
          <button type="submit" class="wa-send-btn" aria-label="Send message">
            <Send :size="16" :stroke-width="2.2" />
          </button>
        </form>
      </div>
    </Transition>

    <!-- Floating Toggle Button -->
    <button
      type="button"
      class="wa-fab"
      :aria-expanded="isOpen"
      aria-controls="whatsapp-chatbot-panel"
      :aria-label="isOpen ? 'Close WhatsApp chat' : 'Open WhatsApp chat'"
      @click="togglePanel"
    >
      <X v-if="isOpen" :size="22" :stroke-width="2.5" />
      <template v-else>
        <MessageCircle :size="22" :stroke-width="2.2" />
        <span class="wa-fab-label">WhatsApp</span>
      </template>
    </button>
  </div>
</template>

<style scoped>
.wa-widget {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
  z-index: 120;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.85rem;
}

.wa-fab {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  background: #128c7e;
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 999px;
  padding: 0.85rem 1.25rem;
  font-weight: 700;
  font-size: 0.92rem;
  cursor: pointer;
  box-shadow: 0 12px 28px rgba(10, 36, 19, 0.28);
  transition: var(--transition);
}

.wa-fab:hover {
  background: #0e7367;
  transform: translateY(-2px);
}

.wa-panel {
  width: min(360px, calc(100vw - 2rem));
  background: var(--offwhite);
  border: 1px solid var(--parchment-border);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 24px 60px rgba(10, 36, 19, 0.28);
  display: flex;
  flex-direction: column;
}

.wa-header {
  background: var(--forest-dark);
  color: #ffffff;
  padding: 1rem 1.15rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}

.wa-header-info {
  display: flex;
  align-items: center;
  gap: 0.65rem;
}

.wa-online-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #25d366;
  box-shadow: 0 0 8px #25d366;
  flex-shrink: 0;
}

.wa-title {
  font-weight: 700;
  font-size: 0.92rem;
  line-height: 1.2;
}

.wa-subtitle {
  font-size: 0.74rem;
  color: rgba(255, 255, 255, 0.75);
}

.wa-close {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: #ffffff;
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.wa-close:hover {
  background: rgba(255, 255, 255, 0.2);
}

.wa-messages {
  padding: 1rem;
  max-height: 320px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  background: var(--cream);
}

.wa-msg {
  max-width: 88%;
  padding: 0.75rem 0.9rem;
  border-radius: 14px;
  font-size: 0.86rem;
  line-height: 1.5;
}

.wa-msg-bot {
  align-self: flex-start;
  background: #ffffff;
  border: 1px solid var(--parchment-border);
  color: var(--charcoal);
}

.wa-msg-bot p {
  font-size: 0.86rem;
  line-height: 1.5;
  color: var(--charcoal);
}

.wa-msg-user {
  align-self: flex-end;
  background: var(--forest);
  color: #ffffff;
}

.wa-msg-user p {
  font-size: 0.86rem;
  line-height: 1.45;
  color: #ffffff;
}

.wa-handoff-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  margin-top: 0.6rem;
  background: #128c7e;
  color: #ffffff;
  font-size: 0.78rem;
  font-weight: 700;
  padding: 0.42rem 0.75rem;
  border-radius: 8px;
}

.wa-handoff-btn:hover {
  background: #0e7367;
}

.wa-quick-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  margin-top: 0.25rem;
}

.wa-quick-chip {
  background: var(--offwhite);
  border: 1px solid var(--forest);
  color: var(--forest);
  font-size: 0.76rem;
  font-weight: 600;
  padding: 0.38rem 0.7rem;
  border-radius: 999px;
  cursor: pointer;
  transition: var(--transition);
}

.wa-quick-chip:hover {
  background: var(--forest);
  color: #ffffff;
}

.wa-input-bar {
  display: flex;
  gap: 0.5rem;
  padding: 0.75rem;
  background: #ffffff;
  border-top: 1px solid var(--parchment-border);
}

.wa-input-bar input {
  flex: 1;
  border: 1.5px solid var(--parchment-border);
  border-radius: 10px;
  padding: 0.55rem 0.75rem;
  font-size: 0.86rem;
  color: var(--charcoal);
}

.wa-input-bar input:focus {
  outline: none;
  border-color: var(--forest);
}

.wa-send-btn {
  background: var(--forest);
  color: #ffffff;
  border: none;
  border-radius: 10px;
  width: 38px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.wa-send-btn:hover {
  background: var(--forest-light);
}

.wa-pop-enter-active,
.wa-pop-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.wa-pop-enter-from,
.wa-pop-leave-to {
  opacity: 0;
  transform: translateY(12px) scale(0.97);
}

@media (max-width: 520px) {
  .wa-widget {
    right: 1rem;
    bottom: 1rem;
  }
  .wa-fab-label {
    display: none;
  }
  .wa-fab {
    padding: 0.9rem;
  }
}
</style>
