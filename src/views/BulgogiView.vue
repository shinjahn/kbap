<template>
  <MenuHeader />
  <BulgogiBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import BulgogiBody from '../molecules/BulgogiBody.vue'

export default {
  name: 'BulgogiView',
  components: {
    MenuHeader,
    BulgogiBody,
  }
}
</script>
