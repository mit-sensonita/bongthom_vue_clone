<script setup>
  import otherannouncements from "@/data/other-announcements.json";
</script>

<template>
  <tbody>

    <!-- Title -->
    <tr class="title2">
      <td>Other Announcements</td>
    </tr>
    <!-- //Title -->

    <!-- List -->
    <tr v-for="(item, index) in otherannouncements" :key="index" class="pinkrow">
      <td>
        » <a href="#" style="color: #000; text-decoration: none;">{{ item.title }}</a>
        &nbsp;({{ item.count }})
      </td>
    </tr>
    <!-- //List -->

  </tbody>
</template>