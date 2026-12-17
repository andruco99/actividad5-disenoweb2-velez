<script setup>
import { ref, watch } from "vue";

const baseURL = "http://localhost:11434/api/chat";
const model = "qwen3:1.7b";

const messages = ref([]);

const inputMsg = ref("");

const isLoading = ref(false);

const saved = localStorage.getItem("chatHistory");
if (saved) {
  try {
    messages.value = JSON.parse(saved);
  } catch {
    messages.value = [];
  }
}

watch(messages, (val) => {
  localStorage.setItem("chatHistory", JSON.stringify(val)), { deep: true };
}, { deep: true });

const clearChat = () => {
  messages.value = [];
  localStorage.removeItem("chatHistory");
};

const sendMessage = async (e) => {
  const text = inputMsg.value.trim();
  if (!text || isLoading.value) return;

  // Add user message immediately
  messages.value.push({ role: "user", content: text });
  inputMsg.value = "";
  isLoading.value = true;

  // Add a temporary "escribiendo" message while waiting for Ollama
  messages.value.push({
    role: "assistant",
    content: "La IA está escribiendo...",
    loading: true,
  });

  try {
    const response = await fetch(baseURL, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        model,
        messages: messages.value.map((m) => ({ role: m.role, content: m.content })),
        stream: false,
      }),
    });

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    const data = await response.json();
    const assistantMsg = data.message?.content?.trim()?.replace(/<[^>]+>/g, "");

    if (assistantMsg) {
      // Replace the loading message with the actual response
      const index = messages.value.length - 1;
      messages.value[index] = { role: "assistant", content: assistantMsg };
    } else {
      messages.value.push({
        role: "assistant",
        content: "Respuesta vacía del modelo.",
      });
    }
  } catch (err) {
    console.error("Error en chat IA:", err);
    messages.value.push({
      role: "assistant",
      content: `Error: ${err instanceof Error ? err.message : "unknown error"}`,
    });
  } finally {
    isLoading.value = false;
  }
};

const handleKeydown = (e) => {
  if (e.key === "Enter" && !e.shiftKey) {
    e.preventDefault();
    sendMessage();
  }
};
</script>

<template>
  <div class="chat-container">
    <div class="chat-header">
      <span>Chat IA</span>
      <button @click="clearChat" class="clear-btn">✖</button>
    </div>

    <div class="chat-messages">
      <div
        v-for="(msg, index) in messages"
        :key="index"
        :class="[
          'message',
          msg.role === 'user' ? 'user-msg' : 'assistant-msg',
          msg.loading ? 'loading-msg' : ''
        ]"
      >
        <span>{{ msg.content }}</span>
      </div>
    </div>

    <form @submit.prevent="sendMessage" class="chat-input">
      <input
        v-model="inputMsg"
        @keydown="handleKeydown"
        placeholder="Escribe un mensaje..."
        class="chat-input-field"
        :disabled="isLoading"
      />
      <button
        type="submit"
        class="chat-submit-btn"
        :disabled="isLoading"
      >
        <span v-if="isLoading">⏳</span>
        Enviar
      </button>
    </form>
  </div>
</template>

<style scoped>
.chat-container {
  max-width: 800px;
  margin: 2rem auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1rem;
  background: #fff;
  box-shadow: var(--shadow);
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.chat-header span {
  font-weight: bold;
  color: var(--dark);
}

.clear-btn {
  background: none;
  border: none;
  color: var(--grey);
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0.2rem 0.4rem;
  border-radius: 4px;
}

.clear-btn:hover {
  background: #f8f8f8;
}

.chat-messages {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  overflow-y: auto;
}

.message {
  max-width: 80%;
  padding: 0.6rem 1rem;
  border-radius: 1.5rem;
  line-height: 1.5;
  word-wrap: break-word;
}

.user-msg {
  background-color: var(--primary);
  color: white;
  margin-left: auto;
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}

.assistant-msg {
  background-color: #f0f0f0;
  color: var(--dark);
  margin-right: auto;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
}

.loading-msg {
  opacity: 0.7;
  font-style: italic;
  color: var(--grey);
}

.chat-input {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

.chat-input-field {
  flex: 1;
  padding: 0.8rem 1rem;
  border: 1px solid #ddd;
  border-radius: 20px;
  font-size: 1rem;
  color: var(--dark);
  background: #fff;
  box-shadow: var(--shadow);
}

.chat-submit-btn {
  padding: 0.6rem 1.2rem;
  border: none;
  border-radius: 20px;
  background-color: var(--primary);
  color: white;
  cursor: pointer;
  font-size: 1rem;
  transition: opacity 0.2s;
}

.chat-submit-btn:hover {
  opacity: 0.9;
}

.chat-submit-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

/* Mobile responsiveness */
@media (max-width: 600px) {
  .chat-container {
    margin: 1rem;
    padding: 0.8rem;
  }

  .chat-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .clear-btn {
    margin-top: 0.5rem;
  }

  .chat-messages {
    padding: 0 0.5rem;
  }

  .chat-input {
    flex-direction: column;
  }

  .chat-submit-btn {
    width: 100%;
  }
}
</style>