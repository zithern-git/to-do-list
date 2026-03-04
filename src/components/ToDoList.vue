<template>
  <div class="container">
    <h1>待办事项列表</h1>
    <ul class="todo-ul">
      <li><input type="radio" />&nbsp;HTML</li>
      <li><input type="radio" />&nbsp;CSS</li>
      <li><input type="radio" />&nbsp;JavaScript</li>
      <li><input type="radio" />&nbsp;Vue</li>
    </ul>
  </div>
</template>

<script lang="ts">
export default {
  name: 'todolist',
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  list-style: none;
  box-sizing: border-box;
}
.container {
  width: 100%;
  max-width: 600px; /* 限制最大宽度，适配大屏 */
  margin: 80px auto;
  padding: 20px;
  /* 核心：给容器加灰色实线边框 */
  border: 2px solid #e0e0e0; /* 宽度2px + 实线 + 浅灰色 */
  border-radius: 8px; /* 可选：圆角，更美观 */
}

h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

/* 给li加底部红色虚线边框 */
.todo-ul li {
  width: 100%;
  padding: 10px 15px;
  /* 方式1：简写（推荐） */
  border-bottom: 1px dashed #2fc466; /* 仅底部边框：宽度1px + 虚线 + 橙红色 */
}

/* 给li:hover加蓝色边框（交互效果） */
.todo-ul li:hover {
  border: 1px solid #2196f3; /* 鼠标悬浮时，li加蓝色实线边框 */
  background: #869bb0;
}
</style>
