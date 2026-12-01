<script setup>
  import joblist from "@/data/job-list.json";
</script>


<template>

  <!-- List -->
  <li v-for="(item, index) in joblist" :key="index">

    <!-- Link -->
    <a href="#">
      <!-- Icon -->
      <img v-if="item.isYellow" src="/src/assets/images/hand_yello.png" alt="new">
      <img v-else src="/src/assets/images/hand.gif" alt="new">
      <!-- //Icon -->
      <b>{{ item.title }}</b>
    </a>
    <!-- //Link -->

    <br>
    <!-- Company -->
    <em>{{ item.company }} <img src="/src/assets/images/point.png" alt="more"></em>
    <!-- //Company -->

  </li>
  <!-- //List -->

</template>