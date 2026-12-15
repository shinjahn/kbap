<template>


  <MenuHeader />
  <DumplingBody />

</template>

<script>

import MenuHeader from '../molecules/MenuHeader.vue'
import DumplingBody from '../molecules/DumplingBody.vue'

export default {
  name: 'DumplingView',
  components: {
    MenuHeader,
    DumplingBody,
  }
}
</script>
