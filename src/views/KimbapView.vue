<template>
  <MenuHeader />
  <KimbapBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue';
import KimbapBody from '../molecules/KimbapBody.vue'


export default {
  name: 'KimbapView',
  components: {
    MenuHeader,
    KimbapBody,
  }
}
</script>
