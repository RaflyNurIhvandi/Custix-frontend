<template>
  <v-container>
    <h2>Pelanggan</h2>
    <v-form v-model="valid" ref="form">
      <v-row>
        <v-col cols="12" md="4">
          <v-text-field v-model="form.nama_pelanggan" @keydown.enter="namaPelanggan" id="nama_pelanggan"
            label="Nama Pelanggan" :rules="namaPelangganRules" required></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-text-field v-model="form.no_telp" @keypress="isNumber($event)" @keydown.enter="noTelp" id="no_telp"
            label="No Telephone" :rules="noTelpRules" required></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-select @change="Gender" v-model="form.gender" id="gender" :rules="genderRules" :items="gender"
            label="Gender"></v-select>
        </v-col>
      </v-row>
      <v-row>
        <v-col cols="12" md="8">
          <v-text-field v-model="form.alamat" @keydown.enter="Alamat" id="alamat" label="Alamat" :rules="alamatRules"
            required></v-text-field>
        </v-col>
        <v-col cols="12" md="4">
          <v-select v-model="form.kategori" id="kategori" :items="kategori" :rules="kategoriRules"
            label="Kategori"></v-select>
        </v-col>
      </v-row>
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
    <div>
      <h2>Data Pelanggan</h2>
      <v-text-field v-model="cari" append-icon="mdi-magnify" label="Pencarian" single-line></v-text-field>
      <v-data-table :headers="headpelanggan" :items="dtpelanggan" :search="cari" :items-per-page="5" class="elevation-1">
        <template v-slot:[`item.tools`]="{ item }">
          <v-icon color="success" @click="edit(item)">
            mdi-pencil
          </v-icon>
          <v-icon color="error" @click="hapus(item)">
            mdi-delete
          </v-icon>
        </template>
      </v-data-table>
    </div>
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
      cari: "",
      apiurl: "http://localhost:8000/api",
      gender: ["laki-laki", "perempuan", "lainnya"],
      kategori: ["instansi", "personal"],
      valid: false,
      dialog: false,
      updateSubmit: false,
      form: {
        id_pelanggan: "",
        nama_pelanggan: "",
        no_telp: "",
        gender: "",
        alamat: "",
        kategori: "",
      },
      dtedit: {
        id_pelanggan: "",
        nama_pelanggan: "",
        no_pelp: "",
        gender: "",
        alamat: "",
        kategori: "",
      },
      dtpelanggan: [],
      headpelanggan: [
        { text: "ID Pelanggan", value: 'id_pelanggan' },
        { text: "Nama Pelanggan", value: "nama_pelanggan" },
        { text: "No Telepphone", value: "no_telp" },
        { text: "Gender", value: "gender" },
        { text: "Alamat", value: "alamat" },
        { text: "Kategori", value: "kategori" },
        { text: "Aksi", value: "tools" },
      ],
      namaPelangganRules: [
        (v) => !!v || 'Nama Pelanggan tidak boleh kosong!',
      ],
      noTelpRules: [
        (v) => !!v || 'No Telephone tidak boleh kosong!',
      ],
      genderRules: [
        (v) => !!v || 'Gender tidak boleh kosong!',
      ],
      alamatRules: [
        (v) => !!v || 'Alamat tidak boleh kosong!',
      ],
      kategoriRules: [
        (v) => !!v || 'Kategori tidak boleh kosong!',
      ],
    }
  },
  computed: {
  },
  watch: {
  },
  methods: {
    hapus(item) {
      Swal.fire({
        title: 'Anda Yakin?',
        text: "Data yang dihapus tidak bisa dikembalikan!",
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes'
      }).then((result) => {
        if (result.isConfirmed) {
          this.dialog = true
          this.$axios
          .delete(this.apiurl + `/delete-pelanggan/${item.id_pelanggan}`)
          .then((ress) => {
            if (ress.data.status == "success") {
              this.dialog = false
              this.swallSuksses()
              this.loadPelanggan()
            } else {
              this.dialog = false
              this.swallError()
            }
          })
        }
      })
    },
    update(form) {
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
          this.$axios
            .put(this.apiurl + '/update-pelanggan/' + form.id_pelanggan, {
              'nama_pelanggan': this.form.nama_pelanggan,
              'no_telp': this.form.no_telp,
              'gender': this.form.gender,
              'alamat': this.form.alamat,
              'kategori': this.form.kategori,
            })
            .then((ress) => {
              if (ress.data.status == "success") {
                this.dialog = false
                this.swallSuksses()
                this.resetForm()
                this.loadPelanggan()
                this.updateSubmit = false
              } else {
                this.dialog = false
                this.swallError()
              }
            })
        }
      })
    },
    edit(item){
      this.updateSubmit = true
      this.dtedit = Object.assign({}, item)
      this.form.id_pelanggan = this.dtedit.id_pelanggan
      this.form.nama_pelanggan = this.dtedit.nama_pelanggan
      this.form.no_telp = this.dtedit.no_telp
      this.form.gender = this.dtedit.gender
      this.form.alamat = this.dtedit.alamat
      this.form.kategori = this.dtedit.kategori
    },
    save() {
      if (this.form.nama_pelanggan == "" || this.form.no_telp == "" || this.form.nama_projek == "" || this.form.tanggal_pesanan == "") {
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
            this.$axios
              .post(this.apiurl + '/save-pelanggan', this.form)
              .then((ress) => {
                if (ress.data.status == "success") {
                  this.swallSuksses()
                  this.resetForm()
                  this.dialog = false
                  this.loadPelanggan()
                } else {
                  this.swallError()
                  this.dialog = false
                  this.loadPelanggan()
                }
              })
          }
        })
      }
    },
    loadPelanggan(){
      this.$axios.get(this.apiurl + '/load-pelanggan')
      .then((ress)=>{
        this.dtpelanggan = ress.data.data
      })
      .catch(() => {
        console.log(err);
      })
    },
    batal() {
      this.updateSubmit = false
      this.resetForm()
    },
    resetForm(){
      this.form.nama_pelanggan = ""
      this.form.no_telp = ""
      this.form.gender = ""
      this.form.alamat = ""
      this.form.kategori = ""
      this.$nextTick(() => {
        this.$refs.form.resetValidation()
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
    baru() {
      document.getElementById("nama_pelanggan").focus()
    },
    namaPelanggan() {
      document.getElementById("no_telp").focus()
    },
    noTelp() {
      document.getElementById("gender").focus()
    },
    Gender() {
      document.getElementById("alamat").focus()
    },
    Alamat() {
      document.getElementById("kategori").focus()
    },
    isNumber(evt) {
      evt = (evt) ? evt : window.event;
      var charCode = (evt.which) ? evt.which : evt.keyCode;
      if ((charCode > 31 && (charCode < 48 || charCode > 57)) && charCode !== 46) {
        evt.preventDefault();;
      } else {
        return true;
      }
    },
  },
  mounted() {
    this.loadPelanggan()
  }
}
</script>
