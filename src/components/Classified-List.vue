<script setup>
  import classifiedlist from "@/data/classified-list.json";
</script>

<template>

  <!-- List -->
  <li v-for="(item, index) in classifiedlist" :key="index">

    <!-- Link -->
    <a href="#"><b>{{ item.title }}</b></a>
    <!-- //Link -->

    <br>

    <!-- Category -->
    <em>{{ item.category }}</em>
    <!-- //Category -->

  </li>
  <!-- //List -->

</template>