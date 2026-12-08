<template>
    <div style="text-align: center;">
        <!-- 語音下拉選單 + 輸入框 + 送出播放語音 -->
        <form class="tts-bar" @submit.prevent="speakCustomText">
            <select
                v-model="selectedVoiceURI"
                class="voice-select"
                :disabled="!displayVoices.length"
                @change="onVoiceChange"
            >
                <option v-if="!displayVoices.length" value="">載入語音中...</option>
                <option
                    v-for="voice in displayVoices"
                    :key="voice.voiceURI"
                    :value="voice.voiceURI"
                >
                    {{ formatVoiceLabel(voice) }}
                </option>
            </select>
            <input
                v-model="text"
                type="text"
                class="tts-input"
                placeholder="輸入想聽的文字（例如日文單字或句子）..."
            />
            <button type="submit">
                {{ isSpeaking ? '停止' : '播放' }}
            </button>
        </form>

        <!-- 語速調整拉把 -->
        <div class="rate-bar">
            <label for="rate-slider">語速：</label>
            <input
                id="rate-slider"
                v-model.number="rate"
                type="range"
                min="0.5"
                max="1.5"
                step="0.1"
                class="rate-slider"
            />
            <span
                class="rate-value"
                title="點擊重置為 1.0x"
                @click="rate = 1"
            >
                {{ rate.toFixed(1) }}x
            </span>
        </div>
    </div>
</template>

<script setup>
    import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue';

    const ttsText = useState('quizTtsText');

    // Speech Synthesis 狀態
    const text = ref('');
    const isSpeaking = ref(false);
    const voices = ref([]);
    const selectedVoiceURI = ref('');
    const rate = ref(1);
    let synth = null;
    let retryTimer = null;

    const startVoiceRetry = () => {
        clearInterval(retryTimer);
        let attempts = 0;

        retryTimer = setInterval(() => {
            attempts++;
            loadVoices();
            if (displayVoices.value.length > 0 || attempts >= 10) {
                clearInterval(retryTimer);
                retryTimer = null;
            }
        }, 200);
    };

    // 優先顯示日語語音；若裝置完全沒有日語語音，則退回顯示全部語音
    const displayVoices = computed(() => {
        const jaList = voices.value.filter(
            (v) => v.lang && v.lang.toLowerCase().startsWith('ja')
        );
        return jaList.length ? jaList : voices.value;
    });

    const formatVoiceLabel = (voice) => {
        const shortName = voice.name
            .replace('Microsoft ', '')
            .replace(' Online (Natural)', ' (自然)');
        return `${shortName} (${voice.lang})`;
    };

    const loadVoices = () => {
        if (!synth) return;
        voices.value = synth.getVoices();

        const currentExists = displayVoices.value.some(
            (v) => v.voiceURI === selectedVoiceURI.value
        );
        if (!currentExists && displayVoices.value.length > 0) {
            selectedVoiceURI.value = displayVoices.value[0].voiceURI;
        }
    };

    const getSelectedVoice = () => {
        if (!displayVoices.value.length) return null;
        return (
            displayVoices.value.find((v) => v.voiceURI === selectedVoiceURI.value) ||
            displayVoices.value[0]
        );
    };

    const onVoiceChange = () => {
        // 如果目前正在念，切語音時先停掉舊的；若輸入框有內容可直接試聽
        if (synth && synth.speaking) {
            synth.cancel();
            isSpeaking.value = false;
        }
        if (text.value.trim()) {
            speakText(text.value);
        }
    };

    const speakText = (rawText) => {
        const content = (rawText || '').trim();
        if (!content || !synth || typeof SpeechSynthesisUtterance === 'undefined') return;

        if (synth.speaking || isSpeaking.value) {
            synth.cancel();
            isSpeaking.value = false;
            return;
        }

        const utterance = new SpeechSynthesisUtterance(content);
        const chosenVoice = getSelectedVoice();
        if (chosenVoice) {
            utterance.voice = chosenVoice;
            utterance.lang = chosenVoice.lang;
        } else {
            utterance.lang = 'ja-JP';
        }
        utterance.rate = rate.value;
        utterance.pitch = 1;

        utterance.onstart = () => {
            isSpeaking.value = true;
        };
        utterance.onend = () => {
            isSpeaking.value = false;
        };
        utterance.onerror = () => {
            isSpeaking.value = false;
        };

        synth.speak(utterance);
    };

    const speakCustomText = () => {
        speakText(text.value);
    };

    onMounted(() => {
        if (typeof window !== 'undefined' && 'speechSynthesis' in window) {
            synth = window.speechSynthesis;
            loadVoices();
            startVoiceRetry();
            if (synth.onvoiceschanged !== undefined) {
                synth.onvoiceschanged = loadVoices;
            }
        }
    });

    onBeforeUnmount(() => {
        if (synth) {
            synth.cancel();
            if (synth.onvoiceschanged === loadVoices) {
                synth.onvoiceschanged = null;
            }
        }
    });

    watch(ttsText, (_ttsText) => {
        if (!_ttsText) return;
        speakText(_ttsText);
        ttsText.value = '';
    });
</script>

<style scoped>
    .tts-bar {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        align-items: center;
        gap: 8px;
        max-width: 640px;
        margin: 12px auto 8px;
        padding: 0 12px;
    }
    .tts-input {
        flex: 1;
        min-width: 180px;
        padding: 8px 12px;
        border-radius: 4px;
        border: 1px solid #353848;
        background-color: #1c1c24;
        color: #ffffff;
    }
    .voice-select {
        max-width: 210px;
        padding: 8px 10px;
        border-radius: 4px;
        border: 1px solid #353848;
        background-color: #1c1c24;
        color: #ffffff;
        cursor: pointer;
    }
    button {
        padding: 8px 16px;
        cursor: pointer;
        background-color: #252530;
        color: white;
        border: 1px solid #353848;
        border-radius: 4px;
    }
    .rate-bar {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 10px;
        max-width: 640px;
        margin: 0 auto 16px;
        padding: 0 12px;
        color: #cccccc;
        font-size: 14px;
    }
    .rate-slider {
        width: 160px;
        accent-color: #6c72cb;
        cursor: pointer;
    }
    .rate-value {
        min-width: 38px;
        text-align: left;
        font-variant-numeric: tabular-nums;
        cursor: pointer;
        color: #ffffff;
    }
    .rate-value:hover {
        text-decoration: underline;
    }
</style>