<template>
  <div class="container mt-3">
    <div class="row">
      <div
        v-for="(item, index) in items"
        :key="index"
        class="col-md-4 mb-4"
      >
        <CardData :item="item" />
      </div>
    </div>
  </div>
</template>

<script>
import CardData from "./CardData.vue";

export default {
  name: "GridData",
  props: {
    items: Array,
  },
  components: { CardData },
};
</script>
