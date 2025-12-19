<template>
  <div>
    <h2>Verify OTP</h2>
    <form @submit.prevent="verifyOtp">
      <input type="text" v-model="otp" placeholder="Enter OTP" />
      <button type="submit">Verify</button>
    </form>
  </div>
</template>

<script>
import axios from 'axios';
import { getAuth, signInWithCustomToken } from "firebase/auth";

export default {
  data() {
    return {
      otp: ''
    };
  },
  methods: {
    async verifyOtp() {
      const phoneNumber = this.$route.query.phoneNumber;
      try {
        const params = new URLSearchParams();
        params.append('phone', phoneNumber);
        params.append('otp', this.otp);
        const response = await axios.post('https://manage.neiyom.com/nxtorder/verify-otp-nxtorder.php', params);

        if (response.status === 200 && response.data.firebase_custom_token) {
          const auth = getAuth();
          await signInWithCustomToken(auth, response.data.firebase_custom_token);
          this.$router.push({ name: 'dashboard' }); // Redirect to a protected route
        } else {
          alert('Invalid OTP or server error.');
        }
      } catch (error) {
        console.error('Error verifying OTP:', error);
        alert('Error verifying OTP.');
      }
    }
  }
};
</script>
