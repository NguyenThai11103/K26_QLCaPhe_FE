<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white ">
                        <h5 class="mt-2 mb-2"><b>THÊM MỚI NHÂN VIÊN</b></h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Họ và Tên</label>
                            <input v-model="create_nhan_vien.ho_va_ten" type="text" class="form-control mt-2" placeholder="Nhập vào họ và tên">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input v-model="create_nhan_vien.email" type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Mật Khẩu</label>
                            <input v-model="create_nhan_vien.mat_khau" type="password" class="form-control mt-2" placeholder="Nhập mật khẩu">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input v-model="create_nhan_vien.so_dien_thoai" type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Chức Vụ</label>
                            <select v-model="create_nhan_vien.ten_chuc_vu" class="form-control mt-2">
                                <option value="">-- Chọn chức vụ --</option>
                                <option value="Quản Lý">Quản Lý</option>
                                <option value="Nhân Viên">Nhân Viên</option>
                            </select>
                        </div>
                        <div>
                            <label>Tình Trạng</label>
                            <select v-model="create_nhan_vien.tinh_trang" class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button @click="themNhanVienTinh()" class="btn btn-primary">Thêm Nhân Viên</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white ">
                        <h5 class="mt-2 mb-2"><b>DANH SÁCH NHÂN VIÊN</b></h5>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Họ và Tên</th>
                                    <th>Email</th>
                                    <th>Số Điện Thoại</th>
                                    <th>Chức Vụ</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value, index) in list_nhan_vien" :key="index">
                                    <tr class="text-center">
                                        <th class="align-middle text-center">{{ index + 1 }}</th>
                                        <td class="align-middle">{{ value.ho_va_ten }}</td>
                                        <td class="align-middle">{{ value.email }}</td>
                                        <td class="align-middle">{{ value.so_dien_thoai }}</td>
                                        <td class="align-middle">{{ value.ten_chuc_vu }}</td>
                                        <td class="align-middle">
                                            <button v-if="value.tinh_trang == 1" class="btn btn-success w-100 btn-sm">Hoạt Động</button>
                                            <button v-else class="btn btn-secondary w-100 btn-sm">Tạm Tắt</button>
                                        </td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button @click="edit_nhan_vien = Object.assign({}, value); index_edit = index" class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">Cập nhật</button>
                                            <button @click="index_delete = index" class="btn btn-danger btn-sm" data-bs-toggle="modal"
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
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật nhân viên</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Họ và Tên</label>
                        <input v-model="edit_nhan_vien.ho_va_ten" type="text" class="form-control mt-2" placeholder="Nhập vào họ và tên">
                    </div>
                    <div class="mb-2">
                        <label>Email</label>
                        <input v-model="edit_nhan_vien.email" type="email" class="form-control mt-2" placeholder="Nhập email">
                    </div>
                    <div class="mb-2">
                        <label>Mật Khẩu</label>
                        <input v-model="edit_nhan_vien.mat_khau" type="password" class="form-control mt-2" placeholder="Nhập mật khẩu">
                    </div>
                    <div class="mb-2">
                        <label>Số Điện Thoại</label>
                        <input v-model="edit_nhan_vien.so_dien_thoai" type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                    </div>
                    <div class="mb-2">
                        <label>Chức Vụ</label>
                        <select v-model="edit_nhan_vien.ten_chuc_vu" class="form-control mt-2">
                            <option value="">-- Chọn chức vụ --</option>
                            <option value="Quản Lý">Quản Lý</option>
                            <option value="Nhân Viên">Nhân Viên</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Tình Trạng</label>
                        <select v-model="edit_nhan_vien.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="capNhatNhanVienTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
                </div>
            </div>
        </div>
    </div>

    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="deleteModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-danger ">
                    <h1 class="modal-title text-white fs-5" id="deleteModalLabel">Xóa nhân viên</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa nhân viên này không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="xoaNhanVienTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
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
            list_nhan_vien: [],
            create_nhan_vien: {
                ho_va_ten: '',
                email: '',
                mat_khau: '',
                so_dien_thoai: '',
                ten_chuc_vu: '',
                tinh_trang: 1
            },
            edit_nhan_vien: {},
            delete_nhan_vien: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadDataNhanVien();
    },
    methods: {
        loadDataNhanVien() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/nhan-vien/get-data')
                .then((res) => {
                    this.list_nhan_vien = res.data.data;
                })
        },
        themNhanVienTinh() {
            const nv_moi = { ...this.create_nhan_vien };
            this.list_nhan_vien.push(nv_moi);
            alert("Đã thêm nhân viên mới (tĩnh)!");
            this.create_nhan_vien = {
                ho_va_ten: '',
                email: '',
                mat_khau: '',
                so_dien_thoai: '',
                ten_chuc_vu: '',
                tinh_trang: 1
            };
        },

        capNhatNhanVienTinh() {
            if (this.index_edit !== -1) {
                this.list_nhan_vien[this.index_edit] = { ...this.edit_nhan_vien };
                alert("Đã cập nhật thành công!");
                this.index_edit = -1;
            }
        },

        xoaNhanVienTinh() {
            if (this.index_delete !== -1) {
                this.list_nhan_vien.splice(this.index_delete, 1);
                alert("Đã xóa nhân viên thành công!");
                this.index_delete = -1;
            }
        }
    },
}
</script>
<style></style> 