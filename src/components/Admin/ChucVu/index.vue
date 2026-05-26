<template>
    <div class="container-fluid">
        <div class="row g-3">

            <!-- THÊM MỚI -->
            <div class="col-12 col-lg-4">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>THÊM CHỨC VỤ</b>
                        </h5>
                    </div>

                    <div class="card-body">

                        <div class="mb-2">
                            <label>Tên Chức Vụ</label>

                            <input v-model="create_chuc_vu.ten_chuc_vu" type="text" class="form-control mt-2"
                                placeholder="Nhập tên chức vụ">
                        </div>

                        <div class="mb-2">
                            <label>Slug Chức Vụ</label>

                            <input v-model="create_chuc_vu.slug_chuc_vu" type="text" class="form-control mt-2"
                                placeholder="Nhập slug chức vụ">
                        </div>

                        <div>
                            <label>Tình Trạng</label>

                            <select v-model="create_chuc_vu.tinh_trang" class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>

                    </div>

                    <div class="card-footer text-end">

                        <button @click="themChucVuTinh()" class="btn btn-primary">
                            Thêm Chức Vụ
                        </button>

                    </div>

                </div>

            </div>

            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>DANH SÁCH CHỨC VỤ</b>
                        </h5>
                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">

                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Chức Vụ</th>
                                    <th>Slug Chức Vụ</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_chuc_vu" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ten_chuc_vu }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.slug_chuc_vu }}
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

                                            <button @click="edit_chuc_vu = Object.assign({}, value); index_edit = index"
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
                        Cập nhật chức vụ
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Tên Chức Vụ</label>

                        <input v-model="edit_chuc_vu.ten_chuc_vu" type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Slug Chức Vụ</label>

                        <input v-model="edit_chuc_vu.slug_chuc_vu" type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select v-model="edit_chuc_vu.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="capNhatChucVuTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">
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
                        Xóa chức vụ
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa chức vụ này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="xoaChucVuTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">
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

            list_chuc_vu: [],

            create_chuc_vu: {
                ten_chuc_vu: '',
                slug_chuc_vu: '',
                tinh_trang: 1
            },

            edit_chuc_vu: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataChucVu();
    },

    methods: {

        loadDataChucVu() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/chuc-vu/get-data')
                .then((res) => {

                    this.list_chuc_vu = res.data.data;

                });

        },

        themChucVuTinh() {

            const data = {
                ...this.create_chuc_vu
            };

            this.list_chuc_vu.push(data);

            alert("Đã thêm chức vụ mới!");

            this.create_chuc_vu = {
                ten_chuc_vu: '',
                slug_chuc_vu: '',
                tinh_trang: 1
            };

        },

        capNhatChucVuTinh() {

            if (this.index_edit !== -1) {

                this.list_chuc_vu[this.index_edit] = {
                    ...this.edit_chuc_vu
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaChucVuTinh() {

            if (this.index_delete !== -1) {

                this.list_chuc_vu.splice(this.index_delete, 1);

                alert("Đã xóa chức vụ thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>