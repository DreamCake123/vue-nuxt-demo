<template>
    <main>
        <h1>Todo List</h1>
        <div>
            <ul>
                <TodoItem v-for="thing in todo_list" :key="thing.id" :todo="thing" />
            </ul>
        </div>
        <div>
            <input v-model="newTodo" placeholder="Add a new todo" />
            <button @click="addTodo">Add</button>
        </div>
    </main>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';
import TodoItem from '@/components/TodoItem.vue';

export default defineComponent({
    components: {
        TodoItem
    },
    setup() {
        const newTodo = ref('');
        const todo_list = ref([]);

        const addTodo = () => {
          console.log(newTodo.value);
            if (newTodo.value.trim()) {
                const newTodoItem = {
                    id: Date.now(),
                    text: newTodo.value.trim(),
                    completed: false
                };
                todo_list.value.push(newTodoItem);

                newTodo.value = '';
            }

        };

        return {
            addTodo,
            newTodo,
            todo_list,
        };
    }
});
</script>
