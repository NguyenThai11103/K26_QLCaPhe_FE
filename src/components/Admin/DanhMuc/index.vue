<template>
    <div class="row g-3">
        <div class="col-12 col-lg-4">
            <div class="card h-100 radius-10 border-top border-0 border-3 border-info shadow-sm">
                <div class="card-header bg-white">
                    <h4 class="mt-2 mb-2"><b>THÊM MỚI DANH MỤC</b></h4>
                </div>
                <div class="card-body">
                    <div class="mb-2">
                        <label>Tên Danh Mục</label>
                        <input v-model="create_danh_muc.ten_danh_muc" type="text" class="form-control mt-2" placeholder="Nhập tên danh mục">
                    </div>
                    <div class="mb-2">
                        <label>Slug Danh Mục</label>
                        <input v-model="create_danh_muc.slug_danh_muc" type="text" class="form-control mt-2" placeholder="nhap-slug-danh-muc">
                    </div>
                    <div class="mb-2">
                        <label>Icon Danh Mục</label>
                        <input v-model="create_danh_muc.icon" type="text" class="form-control mt-2"
                            placeholder="Ví dụ: &lt;i class='fa-solid fa-mug-hot'&gt;&lt;/i&gt;">
                    </div>
                    <div class="mb-2">
                        <label>Tình trạng</label>
                        <select v-model="create_danh_muc.tinh_trang" class="form-control mt-2">
                            <option value="0">Tạm Tắt</option>
                            <option value="1">Hiển Thị</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Danh Mục Cha</label>
                        <select v-model="create_danh_muc.danh_muc_cha" class="form-control mt-2">
                            <option value="0">Không có</option>
                            <option value="1">Món Chính</option>
                        </select>
                    </div>
                </div>
                <div class="card-footer text-end">
                    <button @click="themTinh()" class="btn btn-primary">Thêm Mới</button>
                </div>
            </div>
        </div>

        <div class="col-12 col-lg-8">
            <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
                <div class="card-header ">
                    <h4 class="mt-2 mb-0"><b>DANH SÁCH DANH MỤC</b></h4>
                </div>
                <div class="card-body table-responsive">
                    <table class="table table-bordered table-hover mb-0 ">
                        <thead class="table-primary ">
                            <tr class="text-center">
                                <th>STT</th>
                                <th>Tên Danh Mục</th>
                                <th>Slug Danh Mục</th>
                                <th>Icon</th>
                                <th>Tình Trạng</th>
                                <th>Danh Mục Cha</th>
                                <th>Action</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr v-for="(value, index) in list_danh_muc" :key="index" class="text-center">
                                <th class="align-middle">{{ index + 1 }}</th>
                                <td class="align-middle">{{ value.ten_danh_muc }}</td>
                                <td class="align-middle">{{ value.slug_danh_muc }}</td>
                                <td class="align-middle" v-html="value.icon_danh_muc"></td>
                                <td class="align-middle">
                                    <button v-if="value.tinh_trang == 1" class="btn btn-success w-100">Hiển thị</button>
                                    <button v-else class="btn btn-secondary w-100">Tạm Tắt</button>
                                </td>
                                <td class="align-middle">{{ value.id_danh_muc_cha == 1 ? 'Món Chính' : 'Không có' }}</td>
                                <td class="align-middle d-flex justify-content-center">
                                    <button @click="edit_danh_muc = Object.assign({}, value); index_edit = index" class="btn btn-primary me-2" data-bs-toggle="modal"
                                        data-bs-target="#capnhatDM">Cập nhật</button>
                                    <button @click="delete_danh_muc = value; index_delete = index" class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#delModal">Xóa</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <div class="modal fade" id="capnhatDM" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-primary ">
                        <h1 class="modal-title text-white fs-5" id="exampleModalLabel">Cập nhật Danh Mục</h1>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="mb-2">
                            <label>Tên Danh Mục</label>
                            <input v-model="edit_danh_muc.ten_danh_muc" type="text" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Slug Danh Mục</label>
                            <input v-model="edit_danh_muc.slug_danh_muc" type="text" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Icon Danh Mục</label>
                            <input v-model="edit_danh_muc.icon" type="text" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Tình trạng</label>
                            <select v-model="edit_danh_muc.tinh_trang" class="form-control mt-2">
                                <option value="0">Tạm Tắt</option>
                                <option value="1">Hiển Thị</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Danh Mục Cha</label>
                            <select v-model="edit_danh_muc.danh_muc_cha" class="form-control mt-2">
                                <option value="0">Không có</option>
                                <option value="1">Món Chính</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button @click="suaTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Cập nhật</button>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal fade" id="delModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-danger ">
                        <h1 class="modal-title text-white fs-5" id="exampleModalLabel">Xóa Danh Mục</h1>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="alert alert-danger" role="alert">
                            Bạn có chắc muốn xóa <b class="text-danger">{{ delete_danh_muc.ten_danh_muc }}</b> này không?
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button @click="xoaTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận</button>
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
            list_danh_muc: [],
            create_danh_muc: {
                ten_danh_muc: '',
                slug_danh_muc: '',
                icon: '',
                tinh_trang: 1,
                danh_muc_cha: 0
            },
            edit_danh_muc: {},
            delete_danh_muc: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadData();
    },
    methods: {
        loadData() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/danh-muc/get-data')
                .then((res) => {
                    this.list_danh_muc = res.data.data;
                })
        },
        themTinh() {
            this.list_danh_muc.push({ ...this.create_danh_muc });
            alert("Thêm thành công!");
            this.create_danh_muc = { tinh_trang: 1, danh_muc_cha: 0 };
        },
        suaTinh() {
            if (this.index_edit !== -1) {
                this.list_danh_muc[this.index_edit] = { ...this.edit_danh_muc };
                alert("Cập nhật thành công!");
            }
        },
        xoaTinh() {
            if (this.index_delete !== -1) {
                this.list_danh_muc.splice(this.index_delete, 1);
                alert("Đã xóa!");
            }
        }
    }
}
</script>