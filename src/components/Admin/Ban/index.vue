<template>
  <div class="container-fluid">
    <div class="row g-3">
      <div class="col-lg-4 mb-4">
        <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
          <div class="card-header bg-white text-center">
            <h4 class="fw-bold mt-2 mb-2">THÊM BÀN MỚI</h4>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Khu vực bàn</label>
              <select v-model="create_ban.id_khu_vuc" class="form-select">
                <option value="0">Chọn khu vực</option>
                <option value="1">Khu vực tầng 1</option>
                <option value="2">Khu vực sân vườn</option>
              </select>
            </div>

            <div class="mb-3">
              <label class="form-label">Tên bàn</label>
              <input v-model="create_ban.ten_ban" type="text" class="form-control" placeholder="Nhập tên bàn">
            </div>

            <div class="mb-3">
              <label class="form-label">Tình trạng</label>
              <select v-model="create_ban.tinh_trang" class="form-select">
                <option value="1">Đang trống</option>
                <option value="2">Đang sử dụng</option>
                <option value="0">Bảo trì</option>
              </select>
            </div>
            <div class="card-footer text-end">
              <button @click="themBanTinh()" class="btn btn-primary">Thêm bàn</button>
            </div>

          </div>
        </div>
      </div>

      <div class="col-lg-8">
        <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
          <div class="card-header bg-white text-center">
            <h4 class="fw-bold mb-2 mt-2">DANH SÁCH BÀN</h4>
          </div>
          <div class="card-body">
            <div class="d-flex mb-3">
              <input type="text" class="form-control me-2" placeholder="Tìm kiếm bàn...">
              <button class="btn btn-success text-nowrap">Tìm kiếm</button>
            </div>

            <div class="table-responsive">
              <table class="table table-bordered text-center align-middle">
                <thead>
                  <tr class="bg-primary text-light text-nowrap">
                    <th>#</th>
                    <th>Tên bàn</th>
                    <th>Khu vực</th>
                    <th>Tình trạng</th>
                    <th width="150">Action</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(value, index) in list_ban" :key="index">
                    <td>{{ index + 1 }}</td>
                    <td class="fw-semibold align-middle">{{ value.ten_ban }}</td>
                    <td class="align-middle">{{ value.ten_khu_vuc }}</td>
                    <td>
                      <button v-if="value.tinh_trang == 1" class="btn btn-success w-100 btn-sm">Trống</button>
                      <button v-else-if="value.tinh_trang == 2" class="btn btn-danger w-100 btn-sm">Sử dụng</button>
                      <button v-else class="btn btn-secondary w-100 btn-sm">Bảo trì</button>
                    </td>
                    <td>
                      <button @click="edit_ban = Object.assign({}, value); index_edit = index" class="btn btn-outline-warning btn-sm me-2" data-bs-toggle="modal" data-bs-target="#editTableModal"><i class="fa-solid fa-pen"></i></button>
                      <button @click="index_delete = index; delete_ban = value" class="btn btn-outline-danger btn-sm" data-bs-toggle="modal" data-bs-target="#deleteTableModal"><i class="fa-solid fa-trash"></i></button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="editTableModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header bg-warning">
            <h5 class="modal-title">Sửa thông tin bàn</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body">
            <div class="mb-3">
              <label class="form-label">Tên bàn</label>
              <input v-model="edit_ban.ten_ban" type="text" class="form-control">
            </div>
            <div class="mb-3">
              <label class="form-label">Khu vực</label>
              <select v-model="edit_ban.ten_khu_vuc" class="form-select">
                <option value="Khu vực tầng 1">Khu vực tầng 1</option>
                <option value="Khu vực sân vườn">Khu vực sân vườn</option>
              </select>
            </div>
            <div class="mb-3">
              <label class="form-label">Tình trạng</label>
              <select v-model="edit_ban.tinh_trang" class="form-select">
                <option value="1">Trống</option>
                <option value="2">Sử dụng</option>
                <option value="0">Bảo trì</option>
              </select>
            </div>
          </div>
          <div class="modal-footer">
            <button class="btn btn-secondary" data-bs-dismiss="modal">Hủy</button>
            <button @click="suaBanTinh()" class="btn btn-warning" data-bs-dismiss="modal">Lưu thay đổi</button>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="deleteTableModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header bg-danger text-white">
            <h5 class="modal-title">Xác nhận xóa bàn</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body text-center py-3">
            <h5>Bạn có muốn xoá <span class="text-danger fw-bold">"{{ delete_ban.ten_ban }}"</span> không?</h5>
          </div>
          <div class="modal-footer justify-content-center">
            <button class="btn btn-secondary" data-bs-dismiss="modal">Hủy</button>
            <button @click="xoaBanTinh()" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
export default {
  data() {
    return {
      list_ban: [],
      create_ban: {
        ten_ban: '',
        id_khu_vuc: 0,
        tinh_trang: 1,
        ten_khu_vuc: 'Khu vực tầng 1'
      },
      edit_ban: {},
      delete_ban: {},
      index_edit: -1,
      index_delete: -1
    }
  },
  mounted() {
    this.loadDataBan();
  },
  methods: {
    loadDataBan() {
      axios
        .get('https://bek26.deloydz.io.vn/api/admin/ban/get-data')
        .then((res) => {
          this.list_ban = res.data.data;
        })
    },
    themBanTinh() {
      this.list_ban.push({ ...this.create_ban });
      alert("Thêm bàn thành công!");
      this.create_ban = { ten_ban: '', id_khu_vuc: 0, tinh_trang: 1, ten_khu_vuc: 'Khu vực tầng 1' };
    },
    suaBanTinh() {
      if (this.index_edit !== -1) {
        this.list_ban[this.index_edit] = { ...this.edit_ban };
        alert("Cập nhật bàn thành công!");
        this.index_edit = -1;
      }
    },
    xoaBanTinh() {
      if (this.index_delete !== -1) {
        this.list_ban.splice(this.index_delete, 1);
        alert("Xóa bàn thành công!");
        this.index_delete = -1;
      }
    }
  },
}
</script>