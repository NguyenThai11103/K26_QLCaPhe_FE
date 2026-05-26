<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2"><b>THÊM NHÀ CUNG CẤP</b></h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Nhà Cung Cấp</label>
                            <input v-model="create_nha_cung_cap.ten_nha_cung_cap" type="text" class="form-control mt-2" placeholder="Nhập tên nhà cung cấp">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input v-model="create_nha_cung_cap.email" type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Người Liên Hệ</label>
                            <input v-model="create_nha_cung_cap.nguoi_lien_he" type="text" class="form-control mt-2" placeholder="Nhập tên người liên hệ">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input v-model="create_nha_cung_cap.so_dien_thoai" type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Địa Chỉ</label>
                            <textarea v-model="create_nha_cung_cap.dia_chi" class="form-control mt-2" rows="2" placeholder="Nhập địa chỉ"></textarea>
                        </div>
                        <div class="">
                            <label>Tình Trạng</label>
                            <select v-model="create_nha_cung_cap.tinh_trang" class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button @click="themTinh()" class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2 "><b>DANH SÁCH NHÀ CUNG CẤP</b></h5>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Nhà Cung Cấp</th>
                                    <th>Email</th>
                                    <th>Số Điện Thoại</th>
                                    <th>Người Liên Hệ</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value, index) in list_nha_cung_cap" :key="index">
                                    <tr class="text-center">
                                        <th class="align-middle text-center">{{ index + 1 }}</th>
                                        <td class="align-middle">{{ value.ten_nha_cung_cap }}</td>
                                        <td class="align-middle">{{ value.email }}</td>
                                        <td class="align-middle">{{ value.so_dien_thoai }}</td>
                                        <td class="align-middle">{{ value.nguoi_lien_he }}</td>
                                        <td>
                                            <button v-if="value.tinh_trang == 1"
                                                class="btn btn-success w-100 btn-sm">Hoạt Động</button>
                                            <button v-else class="btn btn-secondary w-100 btn-sm">Tạm Tắt</button>
                                        </td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button @click="edit_nha_cung_cap = Object.assign({}, value); index_edit = index" class="btn btn-primary" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">Cập nhật</button>
                                            <button @click="index_delete = index" class="btn btn-danger" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">Xóa</button>
                                        </td>
                                    </tr>
                                </template>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="modal fade" id="updateModal" tabindex="-1" aria-labelledby="updateModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Nhà Cung Cấp</label>
                        <input v-model="edit_nha_cung_cap.ten_nha_cung_cap" type="text" class="form-control mt-2" placeholder="Nhập tên nhà cung cấp">
                    </div>
                    <div class="mb-2">
                        <label>Email</label>
                        <input v-model="edit_nha_cung_cap.email" type="email" class="form-control mt-2" placeholder="Nhập email">
                    </div>
                    <div class="mb-2">
                        <label>Người Liên Hệ</label>
                        <input v-model="edit_nha_cung_cap.nguoi_lien_he" type="text" class="form-control mt-2" placeholder="Nhập tên người liên hệ">
                    </div>
                    <div class="mb-2">
                        <label>Số Điện Thoại</label>
                        <input v-model="edit_nha_cung_cap.so_dien_thoai" type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                    </div>
                    <div class="mb-2">
                        <label>Địa Chỉ</label>
                        <textarea v-model="edit_nha_cung_cap.dia_chi" class="form-control mt-2" rows="2" placeholder="Nhập địa chỉ"></textarea>
                    </div>
                    <div class="">
                        <label>Tình Trạng</label>
                        <select v-model="edit_nha_cung_cap.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="suaTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
                </div>
            </div>
        </div>
    </div>

    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="deleteModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-danger ">
                    <h1 class="modal-title text-white fs-5" id="deleteModalLabel">Xóa</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="xoaTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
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
            list_nha_cung_cap: [],
            create_nha_cung_cap: { tinh_trang: 1 },
            edit_nha_cung_cap: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadNhaCungCap();
    },
    methods: {
        loadNhaCungCap() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/nha-cung-cap/get-data')
                .then((res) => {
                    this.list_nha_cung_cap = res.data.data;
                })
        },
        themTinh() {
            this.list_nha_cung_cap.push({ ...this.create_nha_cung_cap });
            this.create_nha_cung_cap = { tinh_trang: 1 };
            alert("Đã thêm mới thành công (tĩnh)!");
        },

        suaTinh() {
            if (this.index_edit !== -1) {
                this.list_nha_cung_cap[this.index_edit] = { ...this.edit_nha_cung_cap };
                alert("Đã cập nhật thành công (tĩnh)!");
                this.index_edit = -1;
            }
        },
         xoaTinh() {
            if (this.index_delete !== -1) {
                this.list_nha_cung_cap.splice(this.index_delete, 1);
                alert("Đã xóa thành công (tĩnh)!");
                this.index_delete = -1;
            }
        }
    },
}
</script>
<style></style>