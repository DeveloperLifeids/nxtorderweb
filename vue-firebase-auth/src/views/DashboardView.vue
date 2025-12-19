<template>
  <div>
    <component :is="dashboardComponent" />
  </div>
</template>

<script>
import { getAuth } from "firebase/auth";
import { getFirestore, doc, getDoc, collection, query, where, getDocs, limit } from "firebase/firestore";
import AdminDashboard from '../components/AdminDashboard.vue';
import OrderTakingDashboard from '../components/OrderTakingDashboard.vue';
import NxtOrderDashboard from '../components/NxtOrderDashboard.vue';
import SignUp from '../components/SignUp.vue';
import SaleTeamMemberDashboard from '../components/SaleTeamMemberDashboard.vue';

export default {
  name: 'DashboardView',
  components: {
    AdminDashboard,
    OrderTakingDashboard,
    NxtOrderDashboard,
    SignUp,
    SaleTeamMemberDashboard
  },
  data() {
    return {
      dashboardComponent: null
    };
  },
  async created() {
    const auth = getAuth();
    const user = auth.currentUser;

    if (!user) {
      this.$router.push('/login');
      return;
    }

    const db = getFirestore();
    const profileExists = await this.checkProfile(db, user.uid);

    if (!profileExists) {
      this.dashboardComponent = 'SignUp';
      return;
    }

    const userRole = await this.getUserRole(db, user.uid);
    this.dashboardComponent = this.getDashboardByRole(userRole);
  },
  methods: {
    async checkProfile(db, uid) {
      // Assuming a 'users' collection for user profiles
      const userProfileRef = doc(db, "users", uid);
      const userProfileSnap = await getDoc(userProfileRef);
      return userProfileSnap.exists();
    },
    async getUserRole(db, uid) {
      // 1. Check if user owns a business
      const businessQuery = query(collection(db, "ru_business"), where("uId", "==", uid), limit(1));
      const businessSnap = await getDocs(businessQuery);
      if (!businessSnap.empty) {
        return 'Admin';
      }

      // 2. Check user's businesses from ru_order_module_user_setting
      const userSettingsQuery = query(collection(db, `ru_order_module_user_setting/${uid}/ru_order_module`));
      const userSettingsSnap = await getDocs(userSettingsQuery);

      if (userSettingsSnap.empty) {
        return 'NxtOrder'; // Fallback if no settings
      }

      for (const businessDoc of userSettingsSnap.docs) {
        const channelPartnersQuery = query(collection(db, `${businessDoc.ref.path}/channel_partners`));
        const channelPartnersSnap = await getDocs(channelPartnersQuery);

        for (const docSnap of channelPartnersSnap.docs) {
          const userType = docSnap.data().userType;
          if (["channel_partner", "dealers", "Retailers", "super_stockist"].includes(userType)) {
            return 'NxtOrder';
          }
          if (userType === "order_taker") {
            return 'OrderTaker';
          }
          if (userType === "sale_team_member") {
            return 'SaleTeamMember';
          }
        }
      }

      return 'NxtOrder'; // Default fallback
    },
    getDashboardByRole(role) {
      switch (role) {
        case 'Admin':
          return 'AdminDashboard';
        case 'OrderTaker':
          return 'OrderTakingDashboard';
        case 'NxtOrder':
          return 'NxtOrderDashboard';
        case 'SaleTeamMember':
          return 'SaleTeamMemberDashboard';
        default:
          return 'SignUp';
      }
    }
  }
};
</script>
