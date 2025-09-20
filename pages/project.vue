<template>
  <v-container>
    <h2 class="mb-3">Project</h2>
    <v-form v-model="valid" ref="form">
      <v-row>
        <v-col cols="12" md="6">
          <div v-show="isPel">
            <h2 style="font-weight:normal;">{{ dtPelanggan.nama_pelanggan }}</h2>
            <h5 style="font-weight:normal;">{{ dtPelanggan.alamat }}, Telp. {{ dtPelanggan.no_telp }}</h5>
          </div>
        </v-col>
        <v-col cols="12" md="2">
        </v-col>
        <v-col cols="12" md="4">
          <v-text-field v-model="form.nama_project" @keydown.enter="namaProject" id="nama_project" label="Nama Project"
            :rules="namaProjectRules" required></v-text-field>
        </v-col>
      </v-row>
      <v-row>
        <v-col cols="12" md="8">
          <v-text-field v-model="form.deskripsi_project" @keydown.enter="deskripsiProject" id="deskripsi_project"
            label="Deskripsi Project" :rules="deskripeiProjectRules" required></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-file-input clearable v-model="form.file_project" @keydown.enter="fileProject" id="file_project"
            label="File Project" @change="handleFileChange"></v-file-input>
        </v-col>
      </v-row>
      <v-row>
        <v-col cols="12" md="4">
          <v-text-field v-model="form.tanggal_pesanan" @keydown.enter="tanggalPesanan" id="tanggal_pesanan"
            label="Tanggal Pesanan" :rules="tanggalPesananRules" type="date" required></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-text-field v-model="form.estimasi_selesai" @keydown.enter="estimasiSelesai" id="estimasi_selesai"
            label="Estimasi Selesai" type="date"></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-select :rules="statusRules" v-model="form.status" id="status" :items="status" label="Status"
            required></v-select>
        </v-col>
      </v-row>

      <!-- tombol -->
      <v-row>
        <v-col class="d-flex flex-row mb-6 bg-surface-variant" cols="12" ms="6" md="6">
          <v-btn class="mr-4" color="success" width="150px" @click="baru">baru</v-btn>
          <v-btn class="mr-4" width="150px" color="primary" type="button" name="button" v-show="!updateSubmit"
            @click="save" :disabled="dialog" :loading="dialog">simpan</v-btn>
          <v-btn class="mr-4" width="150px" color="primary" type="button" name="button" v-show="updateSubmit"
            v-on:click="update(form)" isvalid="true">simpan</v-btn>
          <v-btn color="error" class="mr-4" width="150px" @click="batal">batal</v-btn>
        </v-col>
      </v-row>
    </v-form>

    <!-- tabel -->
    <div>
      <h2>Data Project</h2>
      <v-text-field v-model="cari" append-icon="mdi-magnify" label="Pencarian" single-line></v-text-field>
      <v-data-table :headers="headproject" :items="dtproject" :search="cari" :items-per-page="5" class="elevation-1">
        <template v-slot:[`item.status`]="{ item }">
          <v-chip :color="getStatusColor(item.status)" text-color="white" small>
            {{ item.status }}
          </v-chip>
        </template>
        <template v-slot:[`item.tools`]="{ item }">
          <v-icon color="primary" @click="lihat(item)">
            mdi-eye
          </v-icon>
        </template>
      </v-data-table>
    </div>

    <!-- Add Pelanggan -->
    <v-dialog v-model="dialogPelanggan" :scrim="false" persistent width=auto>
      <v-card color="white">
        <v-card-text class="pt-5">
          <div class="d-flex justify-space-between">
            <h3>Data Pelanggan</h3>
            <v-icon @click="closeDialogPelanggan" onmouseover="this.style.color='#E0E0E0'"
              onmouseout="this.style.color='#757575'">
              mdi-close
            </v-icon>
          </div>
          <v-text-field v-model="cariPelanggan" append-icon="mdi-magnify" label="Cari Nama Pelanggan"
            single-line></v-text-field>
          <v-data-table :headers="headDtPelanggan" :items="dtLoadPelanggan" :search="cariPelanggan" :items-per-page="5"
            class="elevation-1">
            <template v-slot:[`item.tools`]="{ item }">
              <v-icon style="color: #69F0AE;" @click="addPelanggan(item)" onmouseover="this.style.color='#00C853'"
                onmouseout="this.style.color='#69F0AE'">
                mdi-plus
              </v-icon>
            </template>
          </v-data-table>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- Lihat Project -->
    <v-dialog v-model="dialogProject" :scrim="false" persistent width="700">
      <v-card color="white">
        <v-card-text class="pt-5">
          <div class="d-flex justify-space-between">
            <h3>Detail Project</h3>
            <v-icon @click="closeDetailProject" onmouseover="this.style.color='#E0E0E0'"
              onmouseout="this.style.color='#757575'">
              mdi-close
            </v-icon>
          </div>
          <v-form class="mt-3" v-model="validProject" ref="formProject">
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field v-model="dtLihat.nama_project" id="lihat_nama_project"
                  label="Nama Project"></v-text-field>
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field v-model="dtLihat.nama_pelanggan" id="lihat_nama_pelanggan" disabled
                  label="Nama Pelanggan"></v-text-field>
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="12">
                <v-textarea rows="2" v-model="dtLihat.deskripsi_project" id="lihat_deskripsi_project"
                  label="Deskripsi Project"></v-textarea>
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="4">
                <v-file-input clearable v-model="dtLihat.file_project" id="lihat_file_project"
                  label="File Project"></v-file-input>
              </v-col>
              <v-col cols="12" md="1">
                <v-icon class="mt-5" color="success" @click="chn_file">
                  mdi-pencil
                </v-icon>
              </v-col>
              <v-col cols="12" md="1">
                <v-icon class="mt-5" color="secondary" @click="download_file" :data-file="dtLihat.file_project">
                  mdi-download
                </v-icon>
              </v-col>
              <v-col cols="12" md="6">
                <v-select :rules="statusRules" v-model="dtLihat.status" id="lihat_status" :items="lihat_status"
                  label="Status" required></v-select>
              </v-col>
            </v-row>
            <v-row>
              <v-col cols="12" md="6">
                <v-text-field v-model="dtLihat.tanggal_pesanan" id="lihat_tanggal_pesanan" label="Tanggal Pesanan"
                  type="date"></v-text-field>
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field v-model="dtLihat.estimasi_selesai" id="lihat_estimasi_selesai" label="Estimasi Selesai"
                  type="date"></v-text-field>
              </v-col>
            </v-row>
            <v-row>
              <v-col class="d-flex flex-row bg-surface-variant" cols="12" ms="6" md="6">
                <v-btn width="150px" color="primary" type="button" name="button" @click="update" :disabled="dialog"
                  :loading="dialog">update</v-btn>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- loading -->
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
import axios from 'axios'

export default {
  data() {
    return {
      lihat_status: ["baru masuk", "dikerjakan", "selesai"],
      dialogProject: false,
      dtLihat: {
        id_project: "",
        id_pelanggan: "",
        nama_pelanggan: "",
        nama_project: "",
        deskripsi_project: "",
        file_project: null,
        tanggal_pesanan: "",
        estimasi_selesai: "",
        status: "",
      },
      dtproject: [],
      headproject: [
        { text: "Nama Project", value: 'nama_project' },
        { text: "Nama Pelanggan", value: 'nama_pelanggan' },
        { text: "File", value: 'file_project' },
        { text: "Status", value: 'status' },
        { text: "Aksi", value: 'tools' },
      ],
      cari: "",
      updateSubmit: false,
      dialog: false,
      status: ["baru masuk", "dikerjakan", "selesai"],
      form: {
        id_pelanggan: "",
        nama_project: "",
        deskripsi_project: "",
        file_project: null,
        tanggal_pesanan: "",
        estimasi_selesai: "",
        status: "",
      },
      cariPelanggan: "",
      dialogPelanggan: false,
      valid: true,
      isPel: false,
      apiurl: "http://localhost:8000/api",
      dtLoadPelanggan: [],
      dtPelanggan: {
        id_pelanggan: "",
        nama_pelanggan: "",
        alamat: "",
        no_telp: "",
      },
      headDtPelanggan: [
        { text: "ID Pelanggan", value: 'id_pelanggan' },
        { text: "Nama Pelanggan", value: 'nama_pelanggan' },
        { text: "Kategori", value: 'kategori' },
        { text: "Aksi", value: 'tools' },
      ],
      namaProjectRules: [
        (v) => !!v || 'Nama Project tidak boleh kosong!',
      ],
      deskripeiProjectRules: [
        (v) => !!v || 'Deskripsi Project tidak boleh kosong!',
      ],
      tanggalPesananRules: [
        (v) => !!v || 'Tanggal Pesanan tidak boleh kosong!',
      ],
      statusRules: [
        (v) => !!v || 'Status tidak boleh kosong!',
      ],
    }
  },
  computed: {

  },
  watch: {

  },
  methods: {
    batal(){
      this.resetForm()

    },
    update() {
      Swal.fire({
        title: 'Anda Yakin?',
        text: "Pastikan data yang diisi sudah benar!",
        icon: 'question',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes'
      }).then((result) => {
        if (result.isConfirmed) {
          this.dialog = true
          if (this.dtLihat.file_project != null) {
            const formData = new FormData()
            formData.append('file', this.dtLihat.file_project)
            this.$axios.post(this.apiurl + '/upload-file-project', formData, {
              headers: {
                'Content-Type': 'multipart/form-data',
              },
            })
              .then((ress) => {
                this.dtLihat.file_project = ress.data.filename
                this.$nextTick(() => {
                  this.$axios.put(this.apiurl + '/update-project/' + this.dtLihat.id_project, {
                    'nama_project': this.dtLihat.nama_project,
                    'deskripsi_project': this.dtLihat.deskripsi_project,
                    'tanggal_pesanan': this.dtLihat.tanggal_pesanan,
                    'file_project': this.dtLihat.file_project,
                    'estimasi_selesai': this.dtLihat.estimasi_selesai,
                    'status': this.dtLihat.status,
                  })
                    .then((ress) => {
                      if (ress.data.status == "success") {
                        this.swallSuksses()
                        this.loadProject()
                        this.dialog = false
                        this.dialogProject = false
                      } else {
                        this.swallError()
                        this.dialog = false
                        this.dialogProject = false
                      }
                    })
                })
              })
          } else {
            this.$axios
              .put(this.apiurl + '/update-project/' + this.dtLihat.id_project, {
                'nama_project': this.dtLihat.nama_project,
                'deskripsi_project': this.dtLihat.deskripsi_project,
                'tanggal_pesanan': this.dtLihat.tanggal_pesanan,
                'file_project': this.dtLihat.file_project,
                'estimasi_selesai': this.dtLihat.estimasi_selesai,
                'status': this.dtLihat.status,
              })
              .then((ress) => {
                if (ress.data.status == "success") {
                  this.dialog = false
                  this.swallSuksses()
                  this.loadProject()
                  this.dialogProject = false
                } else {
                  this.swallError()
                  this.dialog = false
                  this.dialogProject = false
                }
              })
          }
        }

      })
    },
    chn_file() {
      document.getElementById("lihat_file_project").click()
    },
    download_file(evn) {
      const fl = evn.currentTarget.getAttribute("data-file")
      if (this.dtLihat.file_project == null) {
        Swal.fire({
          icon: 'info',
          title: 'File project ini tidak tersedia / kosong',
          showConfirmButton: false,
          timer: 2000
        })
      } else {
        const fileUrl = `http://localhost:8000/download/${fl}`
        const link = document.createElement('a')
        link.href = fileUrl
        link.setAttribute('download', fl)
        document.body.appendChild(link)
        link.click()
        document.body.removeChild(link)
      }
    },
    closeDetailProject() {
      this.dialogProject = false
    },
    lihat(item) {
      this.dialogProject = true
      this.dtLihat = Object.assign({}, item)
      this.dtLihat.file_project = null
    },
    save() {
      if (this.form.id_pelanggan == "" || this.form.nama_project == "" || this.form.deskripsi_project == "" || this.form.tanggal_pesanan == "" || this.form.status == "") {
        Swal.fire({
          icon: 'error',
          title: 'Data belum lengkap!',
          showConfirmButton: false,
          timer: 1000
        })
      } else {
        Swal.fire({
          title: 'Anda Yakin?',
          text: "Pastikan data yang diisi sudah benar!",
          icon: 'question',
          showCancelButton: true,
          confirmButtonColor: '#3085d6',
          cancelButtonColor: '#d33',
          confirmButtonText: 'Yes'
        }).then((result) => {
          if (result.isConfirmed) {
            this.dialog = true
            if (this.form.file_project != null) {
              const formData = new FormData()
              formData.append('file', this.form.file_project)
              this.$axios.post(this.apiurl + '/upload-file-project', formData, {
                headers: {
                  'Content-Type': 'multipart/form-data',
                },
              })
                .then((ress) => {
                  this.form.file_project = ress.data.filename
                  this.$nextTick(() => {
                    this.$axios.post(this.apiurl + '/save-project', this.form)
                      .then((ress) => {
                        if (ress.data.status == "success") {
                          this.swallSuksses()
                          this.resetForm()
                          this.dialog = false
                          this.loadProject()
                        } else {
                          this.swallError()
                          this.dialog = false
                        }
                      })
                  })
                })
            } else {
              this.$axios.post(this.apiurl + '/save-project', this.form)
                .then((ress) => {
                  if (ress.data.status == "success") {
                    this.swallSuksses()
                    this.resetForm()
                    this.dialog = false
                    this.loadProject()
                  } else {
                    this.swallError()
                    this.dialog = false
                  }
                })
            }
          }
        })
      }
    },
    getStatusColor(status) {
      switch (status.toLowerCase()) {
        case 'baru masuk':
          return 'grey'
        case 'dikerjakan':
          return 'orange darken-1'
        case 'selesai':
          return 'green'
        default:
          return 'grey lighten-1'
      }
    },
    resetForm() {
      this.file_project = null
      this.form.id_pelanggan = ""
      this.form.nama_project = ""
      this.form.deskripsi_project = ""
      this.form.file_project = null
      this.form.tanggal_pesanan = ""
      this.form.estimasi_selesai = ""
      this.form.status = ""
      this.dtPelanggan.id_pelanggan = ""
      this.dtPelanggan.nama_pelanggan = ""
      this.dtPelanggan.alamat = ""
      this.dtPelanggan.no_telp = ""
      this.isPel = false
      this.$nextTick(() => {
        this.$refs.form.resetValidation()
      })
    },
    addPelanggan(item) {
      this.dialogPelanggan = false
      this.dtPelanggan = Object.assign({}, item)
      this.form.id_pelanggan = this.dtPelanggan.id_pelanggan
      this.isPel = true
      this.$nextTick(() => {
        document.getElementById("nama_project").focus()
      })
    },
    closeDialogPelanggan() {
      this.dialogPelanggan = false
    },
    baru() {
      this.loadPelanggan()
      this.dialogPelanggan = true
    },
    loadProject() {
      this.$axios.get(this.apiurl + '/load-project')
        .then((ress) => {
          this.dtproject = ress.data.data
        })
        .catch(() => {
          console.log(err);
        })
    },
    loadPelanggan() {
      this.$axios.get(this.apiurl + '/load-pelanggan')
        .then((ress) => {
          this.dtLoadPelanggan = ress.data.data
        })
        .catch(() => {
          console.log(err);
        })
    },
    swallSuksses() {
      Swal.fire({
        position: 'top-end',
        icon: 'success',
        title: 'Berhasil menyimpan data',
        showConfirmButton: false,
        timer: 1000
      })
    },
    swallError() {
      Swal.fire({
        position: 'top-end',
        icon: 'error',
        title: 'Gagal menyimpan data',
        showConfirmButton: false,
        timer: 1000
      })
    },
    namaProject() {
      document.getElementById("deskripsi_project").focus()
    },
    deskripsiProject() {
      document.getElementById("tanggal_pesanan").focus()
    },
    tanggalPesanan() {
      document.getElementById("estimasi_selesai").focus()
    },
    estimasiSelesai() {
      document.getElementById("status").focus()
    },
  },
  mounted() {
    this.loadProject()
  }
}
</script>
