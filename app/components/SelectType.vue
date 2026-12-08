<template>
    <div style="text-align: center;">
        <select v-model="level" class="level-select" style="text-align: center; margin-bottom: 20px;">
            <option value="N5">N5</option>
            <option value="N4">N4</option>
            <option value="N3">N3</option>
        </select>
        &lang;
        <select v-model="testType" class="level-select" style="text-align: center; margin-bottom: 20px;">
            <option value="HiRaGaNa">讀音</option>
            <option value="GrammarSelection">文法選填</option>
            <option value="Sort">排序</option>
            <option value="Word">單字</option>
        </select>
    </div>
</template>

<script setup>
    const level = useState('quizLevel', () => 'N4');
    const testType = useState('quizType', () => 'GrammarSelection');
</script>

<style>
    .level-select {
        padding: 8px 16px;
        cursor: pointer;
        color: white;
        background-color: #252530;
        border: 1px solid #353848;
        border-radius: 4px;
        font-size: 16px;
    }
</style>