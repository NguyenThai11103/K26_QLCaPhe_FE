<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info ">
                    <div class="card-header bg-white ">
                        <h4 class="mt-2 mb-2"><b>THÊM KHU VỰC</b></h4>
                    </div>
                    <div class="card-body">
                        <div class=" mt-2 mb-3">
                            <label>Tên Khu Vực</label>
                            <input v-model="create_khu_vuc.ten_khu_vuc" type="text" class="form-control mt-2" placeholder="Nhập tên khu vực">
                        </div>
                        <div class=" mt-2 mb-3">
                            <label>Mô Tả</label>
                            <textarea v-model="create_khu_vuc.mo_ta" class="form-control mt-2" rows="3" placeholder="Nhập mô tả khu vực"></textarea>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button @click="themKhuVucTinh()" class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card border-top border-0 border-3 border-info">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-2"><b>DANH SÁCH KHU VỰC</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Khu Vực</th>
                                    <th>Mô Tả</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr v-for="(value, index) in list_khu_vuc" :key="index">
                                    <th class="align-middle text-center">{{ index + 1 }}</th>
                                    <td class="align-middle">{{ value.ten_khu_vuc }}</td>
                                    <td class="align-middle">{{ value.mo_ta }}</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button @click="edit_khu_vuc = Object.assign({}, value); index_edit = index" class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">
                                            Cập nhật
                                        </button>
                                        <button @click="index_delete = index" class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">
                                            Xóa
                                        </button>
                                    </td>
                                </tr>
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
                    <div class=" mt-2 mb-3">
                            <label>Tên Khu Vực</label>
                            <input v-model="edit_khu_vuc.ten_khu_vuc" type="text" class="form-control mt-2" placeholder="Nhập tên khu vực">
                        </div>
                        <div class=" mt-2 mb-3">
                            <label>Mô Tả</label>
                            <textarea v-model="edit_khu_vuc.mo_ta" class="form-control mt-2" rows="3" placeholder="Nhập mô tả khu vực"></textarea>
                        </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="capNhatKhuVucTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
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
                    <button @click="xoaKhuVucTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios';
export default {
    name: 'KhuVucBan',
    data() {
        return {
            list_khu_vuc: [],
            create_khu_vuc: {
                ten_khu_vuc: '',
                mo_ta: ''
            },
            edit_khu_vuc: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadKhuVuc();
    },
    methods: {
        loadKhuVuc() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/khu-vuc-ban/get-data')
                .then((res) => {
                    this.list_khu_vuc = res.data.data;
                })
        },
        themKhuVucTinh() {
            this.list_khu_vuc.push({ ...this.create_khu_vuc });
            alert("Thêm thành công (tĩnh)!");
            this.create_khu_vuc = { ten_khu_vuc: '', mo_ta: '' };
        },
        capNhatKhuVucTinh() {
            if (this.index_edit !== -1) {
                this.list_khu_vuc[this.index_edit] = { ...this.edit_khu_vuc };
                alert("Cập nhật thành công (tĩnh)!");
                this.index_edit = -1;
            }
        },
        xoaKhuVucTinh() {
            if (this.index_delete !== -1) {
                this.list_khu_vuc.splice(this.index_delete, 1);
                alert("Xóa thành công (tĩnh)!");
                this.index_delete = -1;
            }
        }
    }
}
</script>

<style></style>