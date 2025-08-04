<template>
  <div :class="msg">vceshi</div>
  <button :disabled="isButtonDisabled" >button</button>
</template>

<script>
export default {
  data() {
    return {
      msg: 'active',
      isButtonDisabled: true
    }
  }
}
</script>



