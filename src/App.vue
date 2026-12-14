<script setup>
import { ref } from 'vue'

// Inputdagi matnni saqlash
const newTask = ref('')

// Rasmda ko'rsatilgan boshlang'ich vazifalar ro'yxati
const tasks = ref([
    { id: 1, text: 'I will wake up at 8 in the morning' },
    { id: 2, text: 'I will practice html for 1 hour' },
    { id: 3, text: 'I will give time for 2 hours css' },
    { id: 4, text: 'Then I will have breakfast' }
])

// Vazifa qo'shish funksiyasi
const addTask = () => {
    const trimmedText = newTask.value.trim()

    // 5-talab: Input bo'sh bo'lsa ro'yxatga qo'shilmaydi
    if (!trimmedText) return

    // 3-talab: Yangi ma'lumot ro'yxatning yuqorisidan (boshidan) qo'shiladi
    tasks.value.unshift({
        id: Date.now(),
        text: trimmedText
    })

    // 4-talab: Ma'lumot qo'shilgandan so'ng input yana bo'sh bo'ladi
    newTask.value = ''
}

// 6-talab: O'chirish tugmasi bosilganda o'sha qator o'chiriladi
const deleteTask = (id) => {
    tasks.value = tasks.value.filter((task) => task.id !== id)
}
</script>

<template>
    <div class="page-wrapper">
        <div class="todo-container">
            <!-- Yuqori qism: Input va Add tugmasi -->
            <div class="input-group">
                <input
                    type="text"
                    v-model="newTask"
                    @keyup.enter="addTask"
                    placeholder="Yangi vazifa kiriting..."
                />
                <button @click="addTask">Add</button>
            </div>

            <!-- Vazifalar ro'yxati -->
            <ul class="todo-list">
                <li v-for="task in tasks" :key="task.id" class="todo-item">
                    <span>{{ task.text }}</span>
                    <button @click="deleteTask(task.id)" class="delete-btn" title="O'chirish">
                        <svg
                            xmlns="http://w3.org"
                            width="16"
                            height="16"
                            fill="currentColor"
                            viewBox="0 0 16 16"
                        >
                            <path
                                d="M5.5 5.5A.5.5 0 0 1 6 6v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5m2.5 0a.5.5 0 0 1 .5.5v6a.5.5 0 0 1-1 0V6a.5.5 0 0 1 .5-.5m3 .5a.5.5 0 0 0-1 0v6a.5.5 0 0 0 1 0z"
                            />
                            <path
                                d="M14.5 3a1 1 0 0 1-1 1H13v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V4h-.5a1 1 0 0 1-1-1V2a1 1 0 0 1 1-1H6a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1h3.5a1 1 0 0 1 1 1zM4.118 4 4 4.059V13a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1V4.059L11.882 4zM2.5 3h11V2h-11z"
                            />
                        </svg>
                    </button>
                </li>
            </ul>
        </div>
    </div>
</template>

<style>
/* Sahifa chetlaridagi oq bo'shliqlarni yo'qotish */
body {
    margin: 0;
    padding: 0;
}
</style>

<style scoped>
.page-wrapper {
    background-color: #3b82f6;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.todo-container {
    background: #ffffff;
    width: 100%;
    max-width: 500px;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
}

.input-group {
    display: flex;
    gap: 15px;
    margin-bottom: 28px;
}

.input-group input {
    flex: 1;
    padding: 12px 15px;
    border: 1.5px solid #93c5fd;
    border-radius: 6px;
    font-size: 16px;
    outline: none;
    color: #374151;
}

.input-group input:focus {
    border-color: #3b82f6;
}

.input-group button {
    background-color: #5b9bd5;
    color: white;
    border: none;
    padding: 12px 26px;
    border-radius: 6px;
    font-size: 16px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
}

.input-group button:hover {
    background-color: #3b82f6;
}

.todo-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.todo-item {
    background-color: #eef2f6;
    border: 1px solid #e2e8f0;
    padding: 10px 14px;
    border-radius: 6px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 15px;
    color: #4b5563;
}

.delete-btn {
    background-color: #2b549e;
    color: white;
    border: none;
    width: 34px;
    height: 34px;
    border-radius: 5px;
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: background 0.2s;
}
.delete-btn:hover {
    background-color: #dc2626;
}
</style>