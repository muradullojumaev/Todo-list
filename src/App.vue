<script setup lang="ts">
import { ref } from 'vue'

interface Task {
    id: number
    text: string
}

const newTask = ref<string>('')
const tasks = ref<Task[]>([])

const addTask = () => {
    const trimmedText = newTask.value.trim()
    if (!trimmedText) return

    tasks.value.unshift({
        id: Date.now(),
        text: trimmedText
    })

    newTask.value = ''
}

const deleteTask = (id: number) => {
    tasks.value = tasks.value.filter((task) => task.id !== id)
}
</script>

<template>
    <div class="page-wrapper">
        <div class="todo-container">
            <div class="input-group">
                <input
                    type="text"
                    v-model="newTask"
                    @keyup.enter="addTask"
                    placeholder="Input the the task"
                />
                <button @click="addTask">Add</button>
            </div>

            <ul v-if="tasks.length > 0" class="todo-list">
                <li v-for="task in tasks" :key="task.id" class="todo-item">
                    <span>{{ task.text }}</span>
                    <button @click="deleteTask(task.id)" class="delete-btn" title="Delete">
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
body {
    margin: 0;
    padding: 0;
    background-color: #ffffff;
}
</style>

<style scoped>
.page-wrapper {
    background-color: #ffffff;
    min-height: 100vh;
    padding: 40px 60px;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.todo-container {
    background: #ffffff;
    width: 100%;
    max-width: 1140px;
    margin: 0 auto;
    padding: 20px 24px;
    border: 1px solid #e5e7eb;
    border-radius: 6px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.input-group {
    display: flex;
    align-items: center;
    gap: 10px;
}

.input-group input {
    flex: 1;
    padding: 8px 12px;
    border: 1px solid #ced4da;
    border-radius: 4px;
    font-size: 15px;
    outline: none;
    color: #212529;
    transition: border-color 0.15s ease-in-out, box-shadow 0.15s ease-in-out;
}

.input-group input:focus {
    border-color: #86b7fe;
    box-shadow: 0 0 0 3px rgba(13, 110, 253, 0.25);
}

.input-group button {
    background-color: #0d6efd;
    color: #ffffff;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    font-size: 15px;
    font-weight: 400;
    cursor: pointer;
    transition: background-color 0.15s ease-in-out;
}

.input-group button:hover {
    background-color: #0b5ed7;
}

.todo-list {
    list-style: none;
    padding: 0;
    margin: 20px 0 0 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.todo-item {
    background-color: #f8f9fa;
    border: 1px solid #dee2e6;
    padding: 10px 14px;
    border-radius: 4px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 15px;
    color: #212529;
}
.delete-btn {
    background-color: #0d6efd;
    color: #ffffff;
    border: none;
    width: 32px;
    height: 32px;
    border-radius: 4px;
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: background-color 0.15s ease-in-out;
}

.delete-btn:hover {
    background-color: #dc3545;
}
</style>