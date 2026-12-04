<!--
  根组件
  - <el-config-provider> 挂中文语言包(全局生效)
    · 日期组件的星期表头取自语言包的 datepicker.weeks(默认英文 sun/mon/...)
    · 日期面板的月份标题取自 dayjs 的 locale(默认英文 "2026 November")
  - 业务布局在 layout/MainLayout.vue
-->
<script setup>
import { RouterView } from 'vue-router'
import zhCn from 'element-plus/es/locale/lang/zh-cn'
</script>

<template>
  <el-config-provider :locale="zhCn">
    <RouterView />
  </el-config-provider>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  height: 100%;
}

#app {
  height: 100%;
}
</style>
