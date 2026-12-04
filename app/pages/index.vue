<template>
    <div style="text-align: center;">
        <!-- 輸入框 + 送出播放語音 -->
        <form class="tts-bar" @submit.prevent="speakCustomText">
            <input
                v-model="ttsText"
                type="text"
                class="tts-input"
                placeholder="輸入想聽的文字（例如日文單字或句子）..."
            />
            <button type="submit">
                {{ isSpeaking ? '停止' : '送出播放' }}
            </button>
        </form>

        <!-- 確保已掛載到 Client 且 data 已經載入完成才顯示，避免 SSR 隨機水合不一致 -->
        <div style="text-align: center;" v-if="isMounted && data && data.length && randomItem">
            <!-- 顯示目前抽題進度與對錯統計 -->
            <p class="progress">
                本輪進度：{{ usedIndices.size }} / {{ data.length }}
                ｜ <span class="stat-correct">對 {{ correctCount }} 題</span>
                ／ <span class="stat-wrong">錯 {{ wrongCount }} 題</span>
            </p>
            <div id="target">
                <p class="topic" v-html="randomItem.topic"></p>
                <!-- 用洗牌後的 shuffledItems 印出選項 -->
                <p class="option-item"
                    :class="{
                        'wrong-item': option.isWrong,
                        'correct-item': isClicked && option.B
                    }" 
                    @click="onClick(option)"
                    v-for="(option, index) in shuffledItems"
                    :key="index">
                    {{ option.A }}
                </p>
                <!-- 用 v-html 讓 <br/> 換行生效 -->
                <p class="explain" v-show="isClicked" v-html="randomItem.explain"></p>
            </div>
        </div>
        <p v-else>載入中...</p>
        <!-- 點擊按鈕可以再次隨機抽一筆 -->
        <button @click="getRandomItem">下一題</button>
        <p id="temp"></p>
    </div>
</template>

<script setup>
    import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue';

    // 1. 直接靜態引入各個級別的 JS 題庫檔案（支援註解）
    import N4HiRaGaNa from '../../assets/data/N4/HiRaGaNa.js';
    import N4GrammarSelection from '../../assets/data/N4/GrammarSelection.js';
    import N4Sort from '../../assets/data/N4/Sort.js';

    // 2. 建立題庫對應表
    const quizDatabases = {
        N4HiRaGaNa,
        N4GrammarSelection,
        N4Sort
    };

    // 3. 取得從 app.vue 傳過來的全域狀態
    const level = useState('quizLevel');
    const testType = useState('quizType');

    // 4. 根據當前 level 初始化對應的資料
    const data = ref(quizDatabases[level.value + testType.value] || []);
    const isClicked = ref(false);
    const currentIndex = ref(0);
    const shuffledItems = ref([]);
    const isMounted = ref(false);
    const usedIndices = ref(new Set());
    const correctCount = ref(0);
    const wrongCount = ref(0);

    // Speech Synthesis 狀態
    const ttsText = ref('');
    const isSpeaking = ref(false);
    const voices = ref([]);
    let synth = null;

    const loadVoices = () => {
        if (!synth) return;
        voices.value = synth.getVoices();
    };

    const pickJapaneseOrDefaultVoice = () => {
        if (!voices.value.length) return null;
        return (
            voices.value.find((v) => v.lang && v.lang.toLowerCase().startsWith('ja')) ||
            voices.value.find((v) => v.default) ||
            voices.value[0]
        );
    };

    const speakText = (text) => {
        const content = (text || '').trim();
        if (!content || !synth || typeof SpeechSynthesisUtterance === 'undefined') return;

        if (synth.speaking || isSpeaking.value) {
            synth.cancel();
            isSpeaking.value = false;
            return;
        }

        const utterance = new SpeechSynthesisUtterance(content);
        const chosenVoice = pickJapaneseOrDefaultVoice();
        if (chosenVoice) {
            utterance.voice = chosenVoice;
            utterance.lang = chosenVoice.lang;
        } else {
            utterance.lang = 'ja-JP';
        }
        utterance.rate = 1;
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
        speakText(ttsText.value);
    };

    const randomItem = computed(() => {
        if (!data.value || data.value.length === 0) return null;
        return data.value[currentIndex.value];
    });

    const resetCurrentOptionStates = () => {
        if (randomItem.value && randomItem.value.item) {
            randomItem.value.item.forEach(opt => {
                opt.isWrong = false;
            });
        }
    };

    const resetScoreStats = () => {
        correctCount.value = 0;
        wrongCount.value = 0;
    };

    // Fisher-Yates 洗牌法，只在抽題 / 切題庫時執行一次
    const shuffleCurrentOptions = () => {
        if (!randomItem.value || !randomItem.value.item) {
            shuffledItems.value = [];
            return;
        }
        const itemsCopy = [...randomItem.value.item];
        for (let i = itemsCopy.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [itemsCopy[i], itemsCopy[j]] = [itemsCopy[j], itemsCopy[i]];
        }
        shuffledItems.value = itemsCopy;
    };

    const validateQuestions = () => {
        if (!data.value || data.value.length === 0) return;

        const invalidQuestions = data.value
            .map((q, index) => ({ index, topic: q.topic, item: q.item }))
            .filter(q => Array.isArray(q.item) && q.item.length > 0 && q.item.every(opt => opt.B === false));

        if (invalidQuestions.length > 0) {
            console.log('發生錯誤：', invalidQuestions);
        }
    };

    // 從尚未抽過的題目索引中隨機挑一題
    const pickUnseenIndex = () => {
        const total = data.value.length;
        if (usedIndices.value.size >= total) {
            usedIndices.value.clear();
            resetScoreStats();
        }

        const availableIndices = [];
        for (let i = 0; i < total; i++) {
            if (!usedIndices.value.has(i)) {
                availableIndices.push(i);
            }
        }

        const randomPick = availableIndices[Math.floor(Math.random() * availableIndices.length)];
        usedIndices.value.add(randomPick);
        return randomPick;
    };

    const initIndex = () => {
        validateQuestions();
        isClicked.value = false;
        usedIndices.value.clear();
        resetScoreStats();

        if (data.value && data.value.length > 0) {
            console.log(data.value.length);
            currentIndex.value = pickUnseenIndex();
            resetCurrentOptionStates();
            shuffleCurrentOptions();
        } else {
            shuffledItems.value = [];
        }
    };

    onMounted(() => {
        isMounted.value = true;
        initIndex();

        if (typeof window !== 'undefined' && 'speechSynthesis' in window) {
            synth = window.speechSynthesis;
            loadVoices();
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

    // 5. 當上方切換 level 或 testType 時，自動切換對應的 JS 題庫並重設索引
    watch(level, (newLevel) => {
        data.value = quizDatabases[newLevel + testType.value] || [];
        if (isMounted.value) {
            initIndex();
        }
    });

    watch(testType, (newType) => {
        data.value = quizDatabases[level.value + newType] || [];
        if (isMounted.value) {
            initIndex();
        }
    });

    const onClick = async (option) => {
        if (isClicked.value) return;

        if (option.B) {
            correctCount.value += 1;
            isClicked.value = true;
        } else {
            option.isWrong = true;
            wrongCount.value += 1;
            isClicked.value = true;

            // 等待 Vue 將 wrong-item、correct-item 與 v-show 的解析顯示更新到 DOM
            await nextTick();

            const target = document.querySelector('#target');
            const temp = document.querySelector('#temp');

            if (target && temp) {
                const cloned = target.cloneNode(true);
                cloned.removeAttribute('id'); // 避免複製出重複的 id

                // 移除複製出來的選項上的 @click 行為（cloneNode 本身不會複製 Vue 事件，但移除 cursor 提示更直覺）
                cloned.querySelectorAll('.option-item').forEach((el) => {
                    el.style.cursor = 'default';
                });

                temp.appendChild(cloned);
            }
        }
    };

    const getRandomItem = () => {
        if (window.getSelection) {
            const selection = window.getSelection();
            if (selection.rangeCount > 0) {
                selection.removeAllRanges();
            }
        }
        if (!data.value || data.value.length === 0) return;

        resetCurrentOptionStates();
        isClicked.value = false;
        currentIndex.value = pickUnseenIndex();
        shuffleCurrentOptions();
        if (typeof window !== 'undefined') {
        window.scrollTo({
            top: 0,
            behavior: 'smooth', // 想要瞬間到頂可改為 'instant'
        });
    }
    };
</script>

<style scoped>
    p {color:#ffffff;}
    :deep(u) {
        color: #ffff00;
    }
    h1 {
        color: #00dc82;
    }
    .tts-bar {
        display: flex;
        justify-content: center;
        gap: 8px;
        max-width: 500px;
        margin: 12px auto 16px;
        padding: 0 12px;
    }
    .tts-input {
        flex: 1;
        padding: 8px 12px;
        border-radius: 4px;
        border: 1px solid #353848;
        background-color: #1c1c24;
        color: #ffffff;
    }
    .progress {
        font-size: 14px;
        color: #a0a4b8;
        margin-bottom: 8px;
    }
    .stat-correct {
        color: #64b391;
        font-weight: bold;
    }
    .stat-wrong {
        color: #bd5659;
        font-weight: bold;
    }
    button {
        padding: 8px 16px;
        cursor: pointer;
        background-color: #252530;
        color: white;
        border: 1px solid #353848;
        border-radius: 4px;
    }
    .topic{
        margin: auto;
        max-width: 500px;
        width: 100%;
        text-align: left;
    }
    .option-item{
        margin: 10px auto;
        max-width: 500px;
        width: 90%;
        padding: 10px;
        border-radius:5px;
        border: 1px solid #353848;
        background-color: #252530;
        cursor: pointer;
        text-align: left;
    }
    .wrong-item{
        background-color: #391d1c;
        color: #bd5659;
        font-weight: bold;
    }
    .correct-item{
        background-color: #1a2c24;
        color:#64b391;
        font-weight: bold;
    }
    .explain{
        margin: auto;
        max-width: 500px;
        width: 100%;
        padding: 10px;
        border-radius:5px;
        background-color: #2a213b;
        text-align: left;
    }
</style>