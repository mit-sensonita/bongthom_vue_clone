<script setup>
  import specialschedule from "@/data/specail-schedule.json";
</script>

<template>
  <tbody>

    <!-- Title -->
    <tr class="title2">
      <td>Special Schedule</td>
    </tr>
    <!-- //Title -->

    <!-- List -->
    <tr v-for="(item, index) in specialschedule" :key="index" class="pinkrow">
      <td>
        » <a href="#" style="color: #000; text-decoration: none;">{{ item.title }}</a>
        &nbsp;({{ item.count }})
      </td>
    </tr>
    <!-- //List -->

  </tbody>
</template>