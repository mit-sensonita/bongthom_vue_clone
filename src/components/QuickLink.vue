<script setup>
  import quickLink from "@/data/quick-links.json";
</script>

<template>
  <tbody>

    <!-- List -->
    <tr v-for="(item, index) in quickLink" :key="index">
      <td style="background-color: #FDE9E9; padding: 1px 5px; font-size: 12px; font-weight: bold;">

        <!-- Link -->
        <a :href="item.href" :target="item.target || '_self'"
           style="color: #000; text-decoration: none;">

          <!-- Icon -->
          <img v-if="item.icon" :src="item.icon" alt="Facebook" style="vertical-align: middle; margin-right: 4px;" />
          <!-- //Icon -->

          <template v-if="!item.icon">» </template>
          {{ item.text }}
        </a>
        <!-- //Link -->

        <!-- New Badge -->
        <span v-if="item.newText" style="color: red; margin-left: 4px;">
          {{ item.newText }}
        </span>
        <!-- //New Badge -->

      </td>
    </tr>
    <!-- //List -->

  </tbody>
</template>