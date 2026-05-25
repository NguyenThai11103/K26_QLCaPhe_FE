<template>
    <div class="container-fluid">
        <div class="row g-3">

            <!-- THÊM MỚI -->
            <div class="col-12 col-lg-4">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>PHÂN CÔNG CA LÀM</b>
                        </h5>
                    </div>

                    <div class="card-body">

                        <div class="mb-2">
                            <label>Nhân Viên</label>

                            <select v-model="create_phan_cong.id_nhan_vien" class="form-control mt-2">

                                <option value="">
                                    -- Chọn nhân viên --
                                </option>

                                <option v-for="(value, index) in list_nhan_vien" :key="index" :value="value.id">
                                    {{ value.ho_va_ten }}
                                </option>

                            </select>
                        </div>

                        <div class="mb-2">
                            <label>Ca Làm Việc</label>

                            <select v-model="create_phan_cong.id_ca_lam_viec" class="form-control mt-2">

                                <option value="">
                                    -- Chọn ca làm việc --
                                </option>

                                <option v-for="(value, index) in list_ca_lam" :key="index" :value="value.id">
                                    {{ value.ten_ca }}
                                </option>

                            </select>
                        </div>

                        <div class="mb-2">
                            <label>Ghi Chú</label>

                            <textarea v-model="create_phan_cong.ghi_chu" rows="3" class="form-control mt-2"></textarea>
                        </div>

                        <div>
                            <label>Tình Trạng</label>

                            <select v-model="create_phan_cong.tinh_trang" class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>

                    </div>

                    <div class="card-footer text-end">

                        <button @click="themPhanCongTinh()" class="btn btn-primary">
                            Phân Công
                        </button>

                    </div>

                </div>

            </div>

            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white d-flex justify-content-between align-items-center">

                        <h5 class="mt-2 mb-2">
                            <b>DANH SÁCH PHÂN CÔNG</b>
                        </h5>

                        <button class="btn btn-success btn-sm">
                            Xuất Excel
                        </button>

                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">

                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Nhân Viên</th>
                                    <th>Ca Làm</th>
                                    <th>Ghi Chú</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_phan_cong" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ho_va_ten }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ten_ca }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ghi_chu }}
                                        </td>

                                        <td class="align-middle">

                                            <button v-if="value.tinh_trang == 1" class="btn btn-success w-100 btn-sm">
                                                Hoạt Động
                                            </button>

                                            <button v-else class="btn btn-secondary w-100 btn-sm">
                                                Tạm Tắt
                                            </button>

                                        </td>

                                        <td class="align-middle d-flex justify-content-center gap-2">

                                            <button
                                                @click="edit_phan_cong = Object.assign({}, value); index_edit = index"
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
                        Cập nhật phân công
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Nhân Viên</label>

                        <select v-model="edit_phan_cong.id_nhan_vien" class="form-control mt-2">

                            <option value="">
                                -- Chọn nhân viên --
                            </option>

                            <option v-for="(value, index) in list_nhan_vien" :key="index" :value="value.id">
                                {{ value.ho_va_ten }}
                            </option>

                        </select>
                    </div>

                    <div class="mb-2">
                        <label>Ca Làm Việc</label>

                        <select v-model="edit_phan_cong.id_ca_lam_viec" class="form-control mt-2">

                            <option value="">
                                -- Chọn ca làm việc --
                            </option>

                            <option v-for="(value, index) in list_ca_lam" :key="index" :value="value.id">
                                {{ value.ten_ca }}
                            </option>

                        </select>
                    </div>

                    <div class="mb-2">
                        <label>Ghi Chú</label>

                        <textarea v-model="edit_phan_cong.ghi_chu" rows="3" class="form-control mt-2"></textarea>
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select v-model="edit_phan_cong.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="capNhatPhanCongTinh()" type="button" class="btn btn-primary"
                        data-bs-dismiss="modal">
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
                        Xóa phân công
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa phân công này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="xoaPhanCongTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">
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

            list_phan_cong: [],

            list_nhan_vien: [],

            list_ca_lam: [],

            create_phan_cong: {
                id_nhan_vien: '',
                id_ca_lam_viec: '',
                ghi_chu: '',
                tinh_trang: 1
            },

            edit_phan_cong: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataPhanCong();
    },

    methods: {

        loadDataPhanCong() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/phan-cong-ca-lam/get-data')
                .then((res) => {

                    this.list_phan_cong = res.data.data;
                    this.list_nhan_vien = res.data.nhan_vien;
                    this.list_ca_lam = res.data.ca_lam;

                });

        },

        themPhanCongTinh() {

            const nhan_vien =
                this.list_nhan_vien.find(
                    v => v.id == this.create_phan_cong.id_nhan_vien
                );

            const ca_lam =
                this.list_ca_lam.find(
                    v => v.id == this.create_phan_cong.id_ca_lam_viec
                );

            const data = {

                ...this.create_phan_cong,

                ho_va_ten: nhan_vien.ho_va_ten,

                ten_ca: ca_lam.ten_ca
            };

            this.list_phan_cong.push(data);

            alert("Đã phân công ca làm thành công!");

            this.create_phan_cong = {
                id_nhan_vien: '',
                id_ca_lam_viec: '',
                ghi_chu: '',
                tinh_trang: 1
            };

        },

        capNhatPhanCongTinh() {

            if (this.index_edit !== -1) {

                const nhan_vien =
                    this.list_nhan_vien.find(
                        v => v.id == this.edit_phan_cong.id_nhan_vien
                    );

                const ca_lam =
                    this.list_ca_lam.find(
                        v => v.id == this.edit_phan_cong.id_ca_lam_viec
                    );

                this.list_phan_cong[this.index_edit] = {

                    ...this.edit_phan_cong,

                    ho_va_ten: nhan_vien.ho_va_ten,

                    ten_ca: ca_lam.ten_ca
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaPhanCongTinh() {

            if (this.index_delete !== -1) {

                this.list_phan_cong.splice(this.index_delete, 1);

                alert("Đã xóa phân công thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>