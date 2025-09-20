<template>
  <v-container>
    <h2 class="mb-3">Project</h2>
    <v-data-table :headers="headProjectSaya" :items="dtProjectSaya" :search="cariSaya" :items-per-page="5"
      class="elevation-1">
      <template v-slot:[`item.status`]="{ item }">
        <v-chip :color="getStatusColor(item.status)" text-color="white" small>
          {{ item.status }}
        </v-chip>
      </template>

      <template v-slot:[`item.tools`]="{ item }">
        <v-icon color="primary" @click="lihatProjectSaya(item)">mdi-eye</v-icon>
      </template>
    </v-data-table>

    <!-- Pop-up Detail -->
    <v-dialog v-model="dialogProjectSaya" :scrim="false" persistent width="700">
      <v-card>
        <v-card-title>Detail Project</v-card-title>
        <v-card-text>
          <v-form>
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field label="Nama Project" v-model="dtLihatProject.nama_project" readonly />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field label="Tanggal Pesanan" v-model="dtLihatProject.tanggal_pesanan" readonly />
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="12">
                <v-textarea label="Deskripsi" v-model="dtLihatProject.deskripsi_project" readonly />
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="6">
                <v-btn color="primary" @click="download_file">
                  <v-icon left>mdi-download</v-icon> DOWNLOAD FILE
                </v-btn>
              </v-col>
              <v-col cols="12" md="6" class="text-right">
                <v-btn class="me-2" color="success" @click="tandaiSelesai(dtLihatProject)">Tandai Selesai</v-btn>
                <v-btn @click="dialogProjectSaya = false">Tutup</v-btn>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- Loading -->
    <v-dialog v-model="dialog" :scrim="false" persistent width="150">
      <v-card color="secondary">
        <v-card-text>
          &nbsp;
          <v-progress-linear indeterminate color="white" class="mb-0" />
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
import Swal from 'sweetalert2'

export default {
  data() {
    return {
      dtProjectSaya: [],
      dtLihatProject: {},
      dialogProjectSaya: false,
      cariSaya: "",
      dialog: false,
      headProjectSaya: [
        { text: "Nama Project", value: "nama_project" },
        { text: "Tanggal Masuk", value: "tanggal_pesanan" },
        { text: "Estimasi", value: "estimasi_selesai" },
        { text: "Status", value: "status" },
        { text: "Aksi", value: "tools" },
      ],
      apiurl: "http://localhost:8000/api",
    }
  },
  methods: {
    download_file() {
      const id = this.dtLihatProject.id_project

      this.$axios.get(`${this.apiurl}/project/check-file/${id}`)
        .then((ress) => {
          if (ress.data.status === 'success') {
            const fileUrl = `http://localhost:8000/download/${ress.data.filename}`
            const link = document.createElement('a')
            link.href = fileUrl
            link.setAttribute('download', ress.data.filename)
            document.body.appendChild(link)
            link.click()
            document.body.removeChild(link)
          } else if (ress.data.status === 'empty') {
            Swal.fire({
              icon: 'info',
              title: 'File tidak tersedia',
              text: ress.data.message,
              showConfirmButton: false,
              timer: 2000
            })
          } else {
            Swal.fire({
              icon: 'error',
              title: 'Gagal mengambil data',
              text: ress.data.message,
              showConfirmButton: false,
              timer: 2000
            })
          }
        })
        .catch(() => {
          Swal.fire({
            icon: 'error',
            title: 'Terjadi kesalahan',
            text: 'Gagal menghubungi server',
            showConfirmButton: false,
            timer: 2000
          })
        })
    },
    loadProjectSaya() {
      this.$axios.get(this.apiurl + "/admin/project").then((res) => {
        this.dtProjectSaya = res.data
      }).catch((err) => {
        console.error(err)
      })
    },
    lihatProjectSaya(item) {
      this.dtLihatProject = Object.assign({}, item)
      this.dialogProjectSaya = true
    },
    tandaiSelesai(project) {
      Swal.fire({
        title: 'Konfirmasi',
        text: 'Apakah project ini sudah selesai?',
        icon: 'question',
        showCancelButton: true,
        confirmButtonText: 'Ya, selesai'
      }).then((confirmRes) => {
        if (confirmRes.isConfirmed) {
          this.dialogProjectSaya = false
          this.$nextTick(() => {
            Swal.fire({
              title: 'Masukkan Link Project Jika Ada',
              input: 'text',
              inputPlaceholder: 'https://...',
              showCancelButton: true,
              confirmButtonText: 'Simpan',
              cancelButtonText: 'Batal'
            }).then((linkRes) => {
              if (linkRes.isConfirmed) {
                this.dialog = true
                this.$axios.post(this.apiurl + "/admin/project/selesaikan", {
                  id_project: project.id_project,
                  link_project: linkRes.value || null
                }).then(() => {
                  this.dialog = false
                  this.loadProjectSaya()
                  this.swallSuksses()
                }).catch(() => {
                  this.dialog = false
                  this.swallError()
                })
              } else {
                this.dialogProjectSaya = true
              }
            })
          })
        }
      })
    },
    getStatusColor(status) {
      switch (status.toLowerCase()) {
        case 'baru masuk': return 'grey'
        case 'dikerjakan': return 'orange darken-1'
        case 'selesai': return 'green'
        default: return 'grey lighten-1'
      }
    },
    swallSuksses() {
      Swal.fire({
        position: 'top-end',
        icon: 'success',
        title: 'Berhasil menyelesaikan project',
        showConfirmButton: false,
        timer: 1000
      })
    },
    swallError() {
      Swal.fire({
        position: 'top-end',
        icon: 'error',
        title: 'Gagal menyelesaikan project',
        showConfirmButton: false,
        timer: 1000
      })
    },
  },
  mounted() {
    this.loadProjectSaya()
  }
}
</script>
