<template>
  <MenuHeader />
  <NoodleBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import NoodleBody from '../molecules/NoodleBody.vue'


export default {
  name: 'NoodleView',
  components: {
    MenuHeader,
    NoodleBody,
  }
}
</script>
