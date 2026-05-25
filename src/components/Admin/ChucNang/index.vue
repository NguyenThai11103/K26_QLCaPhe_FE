<template>
    <div class="container-fluid">
        <div class="row g-3">

            <!-- THÊM MỚI -->
            <div class="col-12 col-lg-4">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>THÊM CHỨC NĂNG</b>
                        </h5>
                    </div>

                    <div class="card-body">

                        <div class="mb-2">
                            <label>Tên Chức Năng</label>

                            <input v-model="create_chuc_nang.ten_chuc_nang" type="text" class="form-control mt-2"
                                placeholder="Nhập tên chức năng">
                        </div>

                    </div>

                    <div class="card-footer text-end">

                        <button @click="themChucNangTinh()" class="btn btn-primary">
                            Thêm Chức Năng
                        </button>

                    </div>

                </div>

            </div>

            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white d-flex justify-content-between align-items-center">

                        <h5 class="mt-2 mb-2">
                            <b>DANH SÁCH CHỨC NĂNG</b>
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
                                    <th>Tên Chức Năng</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_chuc_nang" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ten_chuc_nang }}
                                        </td>

                                        <td class="align-middle d-flex justify-content-center gap-2">

                                            <button
                                                @click="edit_chuc_nang = Object.assign({}, value); index_edit = index"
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
                        Cập nhật chức năng
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Tên Chức Năng</label>

                        <input v-model="edit_chuc_nang.ten_chuc_nang" type="text" class="form-control mt-2">
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="capNhatChucNangTinh()" type="button" class="btn btn-primary"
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
                        Xóa chức năng
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa chức năng này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="xoaChucNangTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">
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

            list_chuc_nang: [],

            create_chuc_nang: {
                ten_chuc_nang: ''
            },

            edit_chuc_nang: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataChucNang();
    },

    methods: {

        loadDataChucNang() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/chuc-nang/get-data')
                .then((res) => {

                    this.list_chuc_nang = res.data.data;

                });

        },

        themChucNangTinh() {

            const data = {
                ...this.create_chuc_nang
            };

            this.list_chuc_nang.push(data);

            alert("Đã thêm chức năng mới!");

            this.create_chuc_nang = {
                ten_chuc_nang: ''
            };

        },

        capNhatChucNangTinh() {

            if (this.index_edit !== -1) {

                this.list_chuc_nang[this.index_edit] = {
                    ...this.edit_chuc_nang
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaChucNangTinh() {

            if (this.index_delete !== -1) {

                this.list_chuc_nang.splice(this.index_delete, 1);

                alert("Đã xóa chức năng thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>