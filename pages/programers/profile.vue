<template>
  <v-container>
    <v-card max-width="800">
      <v-card-title>
        <span class="text-h5">Pengaturan Profil</span>
      </v-card-title>
      <v-card-text>
        <v-row>
          <v-col cols="4" class="text-center">
            <v-avatar size="120" class="mx-auto mb-2" @click="openFotoDialog">
              <template v-if="fotoUrl">
                <v-img :src="fotoUrl" />
              </template>
              <template v-else>
                <v-icon size="64">mdi-account-circle</v-icon>
              </template>
            </v-avatar>
            <div v-if="!fotoUrl" class="mt-2">Foto profile belum tersedia</div>
            <div><strong>Akses:</strong> {{ profile.akses }}</div>
          </v-col>
          <v-col cols="8">
            <v-form>
              <v-text-field v-model="form.name" label="Nama" required />
              <v-text-field v-model="form.email" label="Email" required />
              <v-text-field placeholder="*****" v-model="form.password" label="Password Baru" type="password" />
              <v-text-field v-model="form.no_telp" label="No. Telepon" />
              <v-btn color="primary" @click="simpanPerubahan">Simpan</v-btn>
            </v-form>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>

    <!-- Dialog Foto Profile -->
    <v-dialog v-model="dialogFoto" max-width="500">
      <v-card>
        <v-card-title class="headline">Foto Profile</v-card-title>
        <v-card-text>
          <div v-if="fotoUrl">
            <v-img :src="fotoUrl" max-height="300" contain></v-img>
          </div>
          <div v-else>
            <p>Foto belum tersedia</p>
          </div>
          <v-file-input v-model="fotoFile" label="Upload Foto" accept="image/*" />
        </v-card-text>
        <v-card-actions>
          <v-btn color="primary" @click="uploadFoto">Upload</v-btn>
          <v-btn text @click="dialogFoto = false">Tutup</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-dialog v-model="dialog" :scrim="false" persistent width="150">
      <v-card color="secondary">
        <v-card-text>
          &nbsp;
          <v-progress-linear indeterminate color="white" class="mb-0"></v-progress-linear>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
import Swal from 'sweetalert2'

export default {
  middleware: 'auth',
  data() {
    return {
      dialog: false,
      profile: {},
      form: {
        name: '',
        email: '',
        password: '',
        no_telp: '',
        old_password: ''
      },
      fotoUrl: '',
      fotoFile: null,
      dialogFoto: false,
      defaultFoto: '/default-profile.png',
      apiurl: 'http://localhost:8000/api'
    }
  },
  mounted() {
    this.loadProfile()
  },
  methods: {
    loadProfile() {
      this.$axios.get(this.apiurl + '/profile-admin').then(res => {
        this.profile = res.data.data
        this.form.name = this.profile.name
        this.form.email = this.profile.email
        this.form.no_telp = this.profile.no_telp
        if (this.profile.foto_profile) {
          this.fotoUrl = 'http://localhost:8000/foto_profiles/' + this.profile.foto_profile
        }
      })
    },
    confirmPasswordChange() {
      Swal.fire({
        title: 'Masukkan password lama untuk konfirmasi',
        input: 'password',
        inputLabel: 'Password Lama',
        inputAttributes: {
          autocapitalize: 'off'
        },
        showCancelButton: true,
        confirmButtonText: 'Konfirmasi'
      }).then(result => {
        if (result.isConfirmed && result.value) {
          this.form.old_password = result.value
          this.$nextTick(() => {this.save()})
        } else {
          this.form.password = ''
          this.dialog = false
        }
      })
    },
    simpanPerubahan() {
      Swal.fire({
        title: 'Anda Yakin?',
        text: "Pastikan data yang diisi sudah benar!",
        icon: 'question',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes'
      }).then(result => {
        if (result.isConfirmed) {
          this.dialog = true
          if (this.form.password != "") {
            this.confirmPasswordChange()
          } else {
            this.save()
          }
        }
      })
    },
    save() {
      this.$axios.post(this.apiurl + '/update-profile-admin', this.form).then(res => {
        if (res.data.status === 'success') {
          this.loadProfile()
          this.form.password = ''
          Swal.fire({
            position: 'top-end',
            icon: 'success',
            title: 'Profil diperbarui',
            showConfirmButton: false,
            timer: 1000
          })
          this.dialog = false
        } else {
          Swal.fire({
            position: 'top-end',
            icon: 'error',
            title: res.data.message,
            showConfirmButton: false,
            timer: 1000
          })
          this.dialog = false
        }
      })
    },
    openFotoDialog() {
      this.dialogFoto = true
    },
    uploadFoto() {
      this.dialog = true
      const formData = new FormData()
      formData.append('foto', this.fotoFile)
      this.$axios.post(this.apiurl + '/update-foto-profile-admin', formData, {
        headers: { 'Content-Type': 'multipart/form-data' }
      }).then(res => {
        if (res.data.status === 'success') {
          this.fotoUrl = 'http://localhost:8000/foto_profiles/' + res.data.filename
          this.dialogFoto = false
          this.fotoFile = null
          Swal.fire({
            position: 'top-end',
            icon: 'success',
            title: 'Foto diperbarui',
            showConfirmButton: false,
            timer: 1000
          })
          this.dialog = false
        } else {
          Swal.fire({
            position: 'top-end',
            icon: 'error',
            title: 'Upload gagal',
            showConfirmButton: false,
            timer: 1000
          })
          this.dialog = false
        }
      })
    }
  }
}
</script>

<style scoped>
.v-avatar {
  cursor: pointer;
}
</style>
