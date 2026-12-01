<script setup>
  import otherservices from "@/data/other-services.json";
</script>

<template>
  <tbody>

    <!-- Title -->
    <tr class="title3">
      <td>Other Service</td>
    </tr>
    <!-- //Title -->

    <!-- List -->
    <tr v-for="(item, index) in otherservices" :key="index" class="pinkrow">
      <td>
        » <a href="#" style="color: #000; text-decoration: none;" v-html="item.title"></a>
      </td>
    </tr>
    <!-- //List -->

  </tbody>
</template>