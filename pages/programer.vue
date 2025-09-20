<template>
  <v-container>
    <h2 class="mb-3">Programmer</h2>
    <v-btn class="mb-3" color="primary" @click="dialogAdd = true">
      Tambah Akun <v-icon>mdi-plus</v-icon>
    </v-btn>
    <v-data-table :headers="headers" :items="users" class="elevation-1">
      <template v-slot:[`item.tools`]="{ item }">
        <v-icon color="primary" @click="lihatUser(item)">mdi-eye</v-icon>
        <v-icon v-if="item.akses !== 'master_admin'" color="red" @click="hapus(item.id)">mdi-delete</v-icon>
      </template>
    </v-data-table>
    <v-dialog v-model="dialogAdd" persistent max-width="500px">
      <v-card>
        <v-card-title><span class="text-h5">Tambah User</span></v-card-title>
        <v-card-text>
          <v-text-field v-model="form.name" label="Nama" required></v-text-field>
          <v-text-field v-model="form.email" label="Email" required></v-text-field>
          <v-text-field v-model="form.password" label="Password" type="password" required></v-text-field>
        </v-card-text>
        <v-card-actions>
          <v-btn color="primary" @click="saveUser">Simpan</v-btn>
          <v-btn text @click="dialogAdd = false">Batal</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-dialog v-model="dialogUser" persistent max-width="700px">
      <v-card>
        <v-card-title>
          <span class="text-h5">Detail Programmer & Manajemen Project</span>
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" sm="6">
              <div><strong>Nama:</strong> {{ selectedUser.name }}</div>
              <div><strong>Email:</strong> {{ selectedUser.email }}</div>
              <div><strong>Total Project Runing:</strong> {{ selectedUser.project_count }}</div>
            </v-col>
            <v-col cols="12" sm="6">
              <v-select v-model="selectedProjects" :items="availableProjects" item-value="id_project"
                item-text="nama_project" label="Pilih Project untuk Diberikan" multiple chips></v-select>
              <v-btn color="primary" @click="assignProjects">Tetapkan</v-btn>
            </v-col>
          </v-row>
          <v-divider class="my-3"></v-divider>
          <h3>Project yang sedang dikerjakan:</h3>
          <v-simple-table dense style="width: auto; display: inline-table;" class="mt-3">
            <thead>
              <tr>
                <th>Nama Project</th>
                <th class="text-right">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="project in assignedProjects" :key="project.id_project">
                <td>{{ project.nama_project }}</td>
                <td class="text-right">
                  <v-icon color="error" @click="unassignProject(project.id_project)">mdi-close</v-icon>
                </td>
              </tr>
            </tbody>
          </v-simple-table>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn text @click="dialogUser = false">Tutup</v-btn>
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
  data() {
    return {
      dialog: false,
      users: [],
      headers: [
        { text: 'Nama', value: 'name' },
        { text: 'Email', value: 'email' },
        { text: 'Jumlah Project', value: 'project_count' },
        { text: 'Aksi', value: 'tools' },
      ],
      dialogAdd: false,
      form: {
        name: '',
        email: '',
        password: ''
      },
      dialogUser: false,
      selectedUser: {},
      availableProjects: [],
      selectedProjects: [],
      assignedProjects: [],
      apiurl: 'http://localhost:8000/api'
    }
  },
  mounted() {
    this.getUsers()
  },
  methods: {
    getUsers() {
      this.$axios.get(this.apiurl + '/users').then(res => {
        this.users = res.data.data
      })
    },
    saveUser() {
      if (!this.form.name || !this.form.email || !this.form.password) {
        Swal.fire('Lengkapi semua data!', '', 'warning')
        return
      }
      Swal.fire({
        title: 'Yakin ingin menyimpan user ini?',
        icon: 'question',
        showCancelButton: true,
        confirmButtonText: 'Ya, Simpan'
      }).then(result => {
        if (result.isConfirmed) {
          this.dialog = true
          this.$axios.post(this.apiurl + '/users', this.form).then(res => {
            this.dialog = false
            if (res.data.status === 'success') {
              this.dialogAdd = false
              this.form = { name: '', email: '', password: '' }
              this.getUsers()
              Swal.fire({
                position: 'top-end',
                icon: 'success',
                title: 'Berhasil menyimpan data',
                showConfirmButton: false,
                timer: 1000
              })
            } else {
              Swal.fire({
                position: 'top-end',
                icon: 'error',
                title: 'Gagal menyimpan data',
                showConfirmButton: false,
                timer: 1000
              })
            }
          })
        }
      })
    },
    lihatUser(user) {
      this.selectedUser = user
      this.dialogUser = true
      this.selectedProjects = []
      this.getAvailableProjects()
      this.getAssignedProjects(user.id)
    },
    getAvailableProjects() {
      this.$axios.get(this.apiurl + '/unassigned-projects')
        .then(res => {
          this.availableProjects = res.data.data
        })
    },
    getAssignedProjects(userId) {
      this.$axios.get(`${this.apiurl}/user-projects/${userId}`)
        .then(res => {
          this.assignedProjects = res.data.data
        })
    },
    assignProjects() {
      if (this.selectedProjects.length === 0) {
        Swal.fire('Pilih minimal 1 project!', '', 'warning')
        return
      }
      Swal.fire({
        title: 'Yakin ingin menetapkan project ini?',
        icon: 'question',
        showCancelButton: true,
        confirmButtonText: 'Ya, Simpan'
      }).then(result => {
        if (result.isConfirmed) {
          this.dialog = true
          this.$axios.post(this.apiurl + '/assign-projects', {
            user_id: this.selectedUser.id,
            project_ids: this.selectedProjects
          }).then(res => {
            this.dialog = false
            if (res.data.status === 'success') {
              this.dialogUser = false
              this.getUsers()
              Swal.fire({
                position: 'top-end',
                icon: 'success',
                title: 'Project diberikan',
                showConfirmButton: false,
                timer: 1000
              })
            } else {
              Swal.fire({
                position: 'top-end',
                icon: 'error',
                title: 'Project gagal diberikan',
                showConfirmButton: false,
                timer: 1000
              })
            }
          })
        }
      })
    },
    unassignProject(id) {
      Swal.fire({
        title: 'Batalkan project ini dari programmer?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Ya, Batalkan'
      }).then(result => {
        if (result.isConfirmed) {
          this.dialog = true
          this.$axios.post(this.apiurl + '/unassign-project', {
            project_id: id
          }).then(res => {
            this.dialog = false
            if (res.data.status === 'success') {
              this.getUsers()
              this.getAssignedProjects(this.selectedUser.id)
              this.getAvailableProjects()
              Swal.fire('Project berhasil dibatalkan', '', 'success')
              Swal.fire({
                position: 'top-end',
                icon: 'success',
                title: 'Berhasil dibatalkan',
                showConfirmButton: false,
                timer: 1000
              })
            } else {
              Swal.fire({
                position: 'top-end',
                icon: 'error',
                title: 'Pembatalan gagal',
                showConfirmButton: false,
                timer: 1000
              })
            }
          })
        }
      })
    },
    hapus(id) {
      Swal.fire({
        title: 'Yakin ingin menghapus user ini?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Ya, hapus!'
      }).then(result => {
        if (result.isConfirmed) {
          this.dialog = true
          this.$axios.delete(`${this.apiurl}/users/${id}`).then(res => {
            this.dialog = false
            if (res.data.status === 'success') {
              this.getUsers()
              Swal.fire({
                position: 'top-end',
                icon: 'success',
                title: 'Terhapus!',
                showConfirmButton: false,
                timer: 1000
              })
            } else {
              Swal.fire({
                position: 'top-end',
                icon: 'success',
                title: 'Gagal menghapus!',
                showConfirmButton: false,
                timer: 1000
              })
            }
          })
        }
      })
    }
  }
}
</script>

<style scoped>
.v-data-table .v-icon {
  cursor: pointer;
  margin-right: 8px;
}
</style>
