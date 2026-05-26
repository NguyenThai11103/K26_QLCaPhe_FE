<template>
    <div class="container-fluid">
        <div class="row g-3">

            <!-- THÊM MỚI -->
            <div class="col-12 col-lg-4">

                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>TẠO PHIẾU NHẬP KHO</b>
                        </h5>
                    </div>

                    <div class="card-body">

                        <div class="mb-2">
                            <label>ID Nhân Viên</label>

                            <input v-model="create_phieu.id_nhan_vien" type="number" class="form-control mt-2">
                        </div>

                        <div class="mb-2">
                            <label>Tổng Tiền</label>

                            <input v-model="create_phieu.tong_tien" type="number" class="form-control mt-2">
                        </div>

                        <div class="mb-2">
                            <label>Ghi Chú</label>

                            <textarea v-model="create_phieu.ghi_chu" rows="3" class="form-control mt-2"></textarea>
                        </div>

                    </div>

                    <div class="card-footer text-end">

                        <button @click="themPhieuTinh()" class="btn btn-primary">
                            Tạo Phiếu
                        </button>

                    </div>

                </div>

            </div>

            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">

                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-0">
                            <b>DANH SÁCH PHIẾU NHẬP KHO</b>
                        </h5>
                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">

                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Nhân Viên</th>
                                    <th>Tổng Tiền</th>
                                    <th>Ghi Chú</th>
                                    <th>Ngày Tạo</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_phieu_nhap" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ho_va_ten }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.tong_tien }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ghi_chu }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ngay_tao }}
                                        </td>

                                        <td class="align-middle d-flex justify-content-center gap-2">

                                            <button @click="edit_phieu = Object.assign({}, value); index_edit = index"
                                                class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>

                                            <button @click="index_delete = index" class="btn btn-danger btn-sm"
                                                data-bs-toggle="modal" data-bs-target="#deleteModal">
                                                Xóa
                                            </button>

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

    <!-- UPDATE -->
    <div class="modal fade" id="updateModal" tabindex="-1">
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-primary">

                    <h1 class="modal-title text-white fs-5">
                        Cập nhật phiếu nhập kho
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>ID Nhân Viên</label>

                        <input v-model="edit_phieu.id_nhan_vien" type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tổng Tiền</label>

                        <input v-model="edit_phieu.tong_tien" type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Ghi Chú</label>

                        <textarea v-model="edit_phieu.ghi_chu" rows="3" class="form-control mt-2"></textarea>
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select v-model="edit_phieu.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="capNhatPhieuTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">
                        Lưu thay đổi
                    </button>

                </div>

            </div>

        </div>
    </div>

    <!-- DELETE -->
    <div class="modal fade" id="deleteModal" tabindex="-1">
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-danger">

                    <h1 class="modal-title text-white fs-5">
                        Xóa phiếu nhập kho
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa phiếu nhập kho này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="xoaPhieuTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">
                        Xác nhận xóa
                    </button>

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

            list_phieu_nhap: [],

            create_phieu: {
                id_nhan_vien: '',
                tong_tien: 0,
                ghi_chu: ''
            },

            edit_phieu: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataPhieuNhap();
    },

    methods: {

        loadDataPhieuNhap() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/phieu-nhap-kho/get-data')
                .then((res) => {

                    this.list_phieu_nhap = res.data.data || [];

                });

        },

        themPhieuTinh() {

            const data = {

                ...this.create_phieu,

                ho_va_ten: 'Nhân viên ' + (this.create_phieu.id_nhan_vien || ''),

                ngay_tao: new Date().toISOString().slice(0, 10),

                tinh_trang: 1
            };

            this.list_phieu_nhap.push(data);

            alert("Đã tạo phiếu nhập kho mới!");

            this.create_phieu = {
                id_nhan_vien: '',
                tong_tien: 0,
                ghi_chu: ''
            };

        },

        capNhatPhieuTinh() {

            if (this.index_edit !== -1) {

                this.list_phieu_nhap[this.index_edit] = {
                    ...this.edit_phieu
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaPhieuTinh() {

            if (this.index_delete !== -1) {

                this.list_phieu_nhap.splice(this.index_delete, 1);

                alert("Đã xóa phiếu nhập kho thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>