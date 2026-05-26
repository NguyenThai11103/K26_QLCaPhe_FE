<template>
    <div class="container-fluid">
        <div class="row g-3">

            <!-- THÊM MỚI -->
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>THÊM MỚI NGUYÊN LIỆU</b>
                        </h5>
                    </div>

                    <div class="card-body">

                        <div class="mb-2">
                            <label>Tên Nguyên Liệu</label>

                            <input v-model="create_nguyen_lieu.ten_nguyen_lieu" type="text" class="form-control mt-2"
                                placeholder="Nhập tên nguyên liệu">
                        </div>

                        <div class="mb-2">
                            <label>Đơn Vị Tính</label>

                            <input v-model="create_nguyen_lieu.don_vi_tinh" type="text" class="form-control mt-2"
                                placeholder="Nhập đơn vị tính">
                        </div>

                        <div class="mb-2">
                            <label>Số Lượng Tồn</label>

                            <input v-model="create_nguyen_lieu.so_luong_ton" type="number" class="form-control mt-2"
                                placeholder="Nhập số lượng tồn">
                        </div>

                        <div class="mb-2">
                            <label>Giá Nhập</label>

                            <input v-model="create_nguyen_lieu.gia_nhap" type="number" class="form-control mt-2"
                                placeholder="Nhập giá nhập">
                        </div>

                        <div>
                            <label>Tình Trạng</label>

                            <select v-model="create_nguyen_lieu.tinh_trang" class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>

                    </div>

                    <div class="card-footer text-end">
                        <button @click="themNguyenLieuTinh()" class="btn btn-primary">
                            Thêm Nguyên Liệu
                        </button>
                    </div>

                </div>
            </div>

            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">

                <div class="card radius-10 border-top border-0 border-3 border-info">

                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>DANH SÁCH NGUYÊN LIỆU</b>
                        </h5>
                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Nguyên Liệu</th>
                                    <th>ĐVT</th>
                                    <th>Số Lượng</th>
                                    <th>Giá Nhập</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_nguyen_lieu" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ten_nguyen_lieu }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.don_vi_tinh }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.so_luong_ton }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.gia_nhap }} VNĐ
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
                                                @click="edit_nguyen_lieu = Object.assign({}, value); index_edit = index"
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
                        Cập nhật nguyên liệu
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Tên Nguyên Liệu</label>

                        <input v-model="edit_nguyen_lieu.ten_nguyen_lieu" type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Đơn Vị Tính</label>

                        <input v-model="edit_nguyen_lieu.don_vi_tinh" type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Số Lượng Tồn</label>

                        <input v-model="edit_nguyen_lieu.so_luong_ton" type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Giá Nhập</label>

                        <input v-model="edit_nguyen_lieu.gia_nhap" type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select v-model="edit_nguyen_lieu.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="capNhatNguyenLieuTinh()" type="button" class="btn btn-primary"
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
                        Xóa nguyên liệu
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa nguyên liệu này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button @click="xoaNguyenLieuTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">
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

            list_nguyen_lieu: [],

            create_nguyen_lieu: {
                ten_nguyen_lieu: '',
                don_vi_tinh: '',
                so_luong_ton: 0,
                gia_nhap: 0,
                tinh_trang: 1
            },

            edit_nguyen_lieu: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataNguyenLieu();
    },

    methods: {

        loadDataNguyenLieu() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/nguyen-lieu/get-data')
                .then((res) => {

                    this.list_nguyen_lieu = res.data.data;

                });

        },

        themNguyenLieuTinh() {

            const data = {
                ...this.create_nguyen_lieu
            };

            this.list_nguyen_lieu.push(data);

            alert("Đã thêm nguyên liệu mới!");

            this.create_nguyen_lieu = {
                ten_nguyen_lieu: '',
                don_vi_tinh: '',
                so_luong_ton: 0,
                gia_nhap: 0,
                tinh_trang: 1
            };
        },

        capNhatNguyenLieuTinh() {

            if (this.index_edit !== -1) {

                this.list_nguyen_lieu[this.index_edit] = {
                    ...this.edit_nguyen_lieu
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaNguyenLieuTinh() {

            if (this.index_delete !== -1) {

                this.list_nguyen_lieu.splice(this.index_delete, 1);

                alert("Đã xóa nguyên liệu thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>