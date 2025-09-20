<template>
  <v-app dark>
    <v-navigation-drawer v-model="drawer" :mini-variant="miniVariant" :clipped="clipped" fixed app
      color="deep-purple darken-1" dark>
      <v-list>
        <v-list-item v-for="(item, i) in dashboard" :key="i" :to="item.to" router exact>
          <v-list-item-action>
            <v-icon>{{ item.icon }}</v-icon>
          </v-list-item-action>
          <v-list-item-content>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>

        <!-- <v-list-subheader class="ms-3" style="color: #CFD8DC;">MASTER DATA</v-list-subheader> -->
        <v-list-item v-for="(item, i) in masterdata" :key="i" :to="item.to" router exact>
          <v-list-item-action>
            <v-icon>{{ item.icon }}</v-icon>
          </v-list-item-action>
          <v-list-item-content>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>
        <!-- <v-list-subheader class="ms-3" style="color: #CFD8DC;">TRANSAKSI</v-list-subheader> -->
        <v-list-item v-for="(item, i) in transaksi" :key="i" :to="item.to" router exact>
          <v-list-item-action>
            <v-icon>{{ item.icon }}</v-icon>
          </v-list-item-action>
          <v-list-item-content>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>
    <v-app-bar :clipped-left="clipped" fixed app color="deep-purple lighten-5">
      <v-app-bar-nav-icon @click.stop="drawer = !drawer" />
      <v-btn icon @click.stop="clipped = !clipped">
        <v-icon>mdi-{{ `chevron-${clipped ? 'right' : 'left'}` }}</v-icon>
      </v-btn>
      <v-toolbar-title>
        <v-img class="mx-auto my-6" max-width="120" src="/custix-no-bg.png"></v-img>
      </v-toolbar-title>
      <v-spacer />
      <v-btn icon @click.stop="rightDrawer = !rightDrawer">
        <v-icon>mdi-account-tie</v-icon>
      </v-btn>
    </v-app-bar>
    <v-main>
      <v-container>
        <Nuxt />
      </v-container>
    </v-main>
    <v-navigation-drawer v-model="rightDrawer" :right="right" temporary fixed>
      <v-list>
        <v-list-item @click.native="right = !right">
          <v-list-item-action>
            <v-icon light> mdi-repeat </v-icon>
          </v-list-item-action>
          <v-list-item-title>Switch drawer (click me)</v-list-item-title>
        </v-list-item>
        <div style="padding-left: 10%; padding-right: 10%;">
          <div style="text-align: center;" class="mt-5">
            <v-icon class="mdi-48px">mdi-account-circle</v-icon><br>
            Nama : <b>{{ user }}</b>
            <p>Status : <b>{{ akses }}</b></p>
            <v-btn block id="out" app color="deep-purple darken-1" @click.prevent="logout"><span style="color: white;">
                Log Out </span></v-btn>
          </div>
        </div>
      </v-list>
    </v-navigation-drawer>
    <v-footer :absolute="!fixed" app color="deep-purple lighten-5">
      <span>&copy; {{ new Date().getFullYear() }} Copyright <b>
          <a target="_blank" href="#" style="text-decoration:none">
            Custix
          </a></b> . All Rights Reserved.</span>
    </v-footer>
  </v-app>
</template>
<script>
import axios from 'axios'
export default {
  name: 'DefaultLayout',
  data() {
    return {
      apiurl: "http://localhost:8000/api",
      akses: "",
      user: "",
      id_user: "",
      clipped: false,
      drawer: false,
      fixed: true,
      miniVariant: false,
      right: true,
      rightDrawer: false,
      title: 'Belanja Aja',
      dashboard: "",
    }
  },
  computed: {
  },
  watch: {
  },
  methods: {
    async logout() {
      await this.$auth.logout()
      this.$router.push('/login')
    },
    pushuser() {
      try {
        this.user = this.$auth.user.name
        this.id_user = this.$auth.user.id
        document.getElementById('out').style.display = 'block'
      } catch (error) {
        document.getElementById('out').style.display = 'none'
        this.user = error
      }
    },
    getakses() {
      axios.get(this.apiurl + '/akses')
        .then((ress) => {
          const user = ress.data.filter((user) => user.id === this.id_user);
          if (user[0].akses == "master_admin") {
            this.akses = "Master Admin"
          } else {
            this.akses = "Admin"
          }
        })
        .then(() => {
          if (this.akses == "Master Admin") {
            if (this.$router.history._startLocation == "/") {
              this.$router.push('/')
            } else if (this.$router.history._startLocation == "/pelanggan") {
              this.$router.push('/pelanggan')
            } else if (this.$router.history._startLocation == "/project") {
              this.$router.push('/project')
            } else if (this.$router.history._startLocation == "/programer") {
              this.$router.push('/programer')
            } else if (this.$router.history._startLocation == "/profile") {
              this.$router.push('/profile')
            }
            var dhs = [
              { icon: 'mdi-home', title: 'Dashboard', to: '/' },
              { icon: 'mdi-account-multiple', title: 'Pelanggan', to: '/pelanggan' },
              { icon: 'mdi-cellphone-link', title: 'Project', to: '/project' },
              { icon: 'mdi-lan', title: 'Programmer', to: '/programer' },
              { icon: 'mdi-account', title: 'Profile', to: '/profile' },
            ]
            this.dashboard = dhs
          } else if (this.akses == "Admin") {
            if (this.$router.history._startLocation == "/programers/dashboard_programer") {
              this.$router.push('/programers/dashboard_programer')
            } else if (this.$router.history._startLocation == "/programers/project") {
              this.$router.push('/programers/project')
            } else if (this.$router.history._startLocation == "/programers/profile") {
              this.$router.push('/programers/profile')
            }
            var dhs = [
              { icon: 'mdi-home', title: 'Dashboard', to: '/programers/dashboard_programer' },
              { icon: 'mdi-cellphone-link', title: 'Project', to: '/programers/project' },
              { icon: 'mdi-account', title: 'Profile', to: '/programers/profile' },
            ]
            this.dashboard = dhs
          } else {
            this.$router.push('/login')
          }
        })
        .catch(() => {
          this.$router.push('/login')
        })
    },
    halamanKhususMaster(path) {
      const list = ['/', '/pelanggan', '/project', '/programer', '/profile',]
      return list.includes(path)
    },
    halamanKhususAdmin(path) {
      const list = ['/programers/dashboard_programer', '/programers/project', '/programers/profile']
      return list.includes(path)
    },
    cekAkses() {
      const akses = this.$auth?.user?.akses
      const currentRoute = this.$route.path
      const bebasAkses = ['/login', '/logout', '/akses']
      if (bebasAkses.includes(currentRoute)) return

      if (akses === 'admin' && this.halamanKhususMaster(currentRoute)) {
        this.$router.replace('/programers/dashboard_programer').then(() => {
          this.$router.go()
        })
      }

      if (akses === 'master_admin' && this.halamanKhususAdmin(currentRoute)) {
        this.$router.replace('/').then(() => {
          this.$router.go()
        })
      }
    }
  },
  mounted() {
    this.cekAkses()
    this.pushuser()
    this.getakses()
  },
}
</script>
