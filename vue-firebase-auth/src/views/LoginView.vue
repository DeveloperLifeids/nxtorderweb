<template>
  <div>
    <h2>Login</h2>
    <form @submit.prevent="sendOtp">
      <input type="text" v-model="phoneNumber" placeholder="Enter phone number" />
      <button type="submit">Send OTP</button>
    </form>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      phoneNumber: ''
    };
  },
  methods: {
    async sendOtp() {
      try {
        const params = new URLSearchParams();
        params.append('phone', this.phoneNumber);
        const response = await axios.post('https://manage.neiyom.com/send-otp.php', params);
        if (response.status === 200) {
          this.$router.push({ name: 'verify', query: { phoneNumber: this.phoneNumber } });
        } else {
          alert('Failed to send OTP');
        }
      } catch (error) {
        console.error('Error sending OTP:', error);
        alert('Error sending OTP');
      }
    }
  }
};
</script>
