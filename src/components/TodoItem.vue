<template>
    <li>
        <input type="checkbox" :checked="todo.completed" @change="toggleCompleted" />
        <span :class="{ completed: todo.completed }">{{ todo.text }}</span>
    </li>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import type { PropType } from 'vue';

interface Todo {
    text: string;
    completed: boolean;
}

export default defineComponent({
    props: {
        todo: {
            type: Object as PropType<Todo>,
            required: true
        }
    },
    methods: {
        toggleCompleted() {
          this.$props.todo.completed = !this.$props.todo.completed;
        }
    }
});
</script>

<style scoped>
.completed {
    text-decoration: line-through;
}
</style>
