<template>
  <div id="app">
    <!-- 3.使用 -->
    <ToDoList></ToDoList>
  </div>
</template>

<script lang="ts">
import ToDoList from './components/ToDoList.vue' // 1.引入
export default {
  name: 'app',
  components: {
    ToDoList, // 2.注册
  },
}
</script>
