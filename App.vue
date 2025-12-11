<template>
  <div>
    <!-- Login page -->
    <LoginBox v-if="!isLoggedIn" @login-success="handleLoginSuccess" />

    <!-- Books grid -->
    <div v-else class="container mt-5">
      <h2 class="mb-3">Login Successful</h2>
      <p>You have successfully logged in</p>
      <h2 class="mt-4">Books</h2>
      <GridData :items="books" />
    </div>
  </div>
</template>

<script>
import LoginBox from "./components/Login.vue";
import GridData from "./components/GridData.vue";

export default {
  name: "App",
  components: { LoginBox, GridData },
  data() {
    return {
      books: [],
      isLoggedIn: false,
    };
  },
  methods: {
    async handleLoginSuccess() {
      try {
        const res = await fetch("https://cis255.vercel.app/api", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ password: "cardinals" }),
        });

        const data = await res.json();
        this.books = data.books || [];
        this.isLoggedIn = true;
      } catch (err) {
        alert("Error fetching data: " + err.message);
      }
    },
  },
};
</script>

