<template>

<MenuHeader />
<ComboBody />

</template>

<script>

import MenuHeader from '../molecules/MenuHeader.vue'
import ComboBody from '../molecules/ComboBody.vue'

export default {
  name: 'ComboView',
  components: {
    MenuHeader,
    ComboBody,
  }
}
</script>
