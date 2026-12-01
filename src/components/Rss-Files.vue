<script setup>
  import rssfiles from "@/data/rss-files.json";
</script>

<template>
  <tbody>

    <!-- List -->
    <tr v-for="(item, index) in rssfiles" :key="index" class="pinkrow2">
      <td>
        <a href="#">
          <img src="/src/assets/images/wifi.gif" alt="wifi" class="wifis">
          {{ item.title }}
        </a>
      </td>
    </tr>
    <!-- //List -->

    <!-- Download Link -->
    <tr class="pinkrow2">
      <td><b><a href="#">Click here</a></b> to download an RSS browser</td>
    </tr>
    <!-- //Download Link -->

  </tbody>
</template>
