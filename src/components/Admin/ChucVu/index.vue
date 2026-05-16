<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card  radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>THÊM CHỨC VỤ</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Chức Vụ</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên chức vụ">
                        </div>
                        <div class="mb-2">
                            <label>Slug Chức Vụ</label>
                            <input type="text" class="form-control mt-2" placeholder="Slug (tự động từ tên)">
                        </div>
                        <div class="mb-2">
                            <label>Tình Trạng</label>
                            <select class="form-control mt-2">
                                <option value="1" selected>Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH CHỨC VỤ</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Chức Vụ</th>
                                    <th>Slug</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value,index) in list_chuc_vu" :key="index">
                                    <tr class="text-center">
                                        <th class="align-middle">{{ index + 1 }}</th>
                                        <td class="align-middle">{{ value.ten_chuc_vu }}</td>
                                        <td class="align-middle">{{ value.slug }}</td>
                                        <td class="align-middle">
                                            <button v-if="value.tinh_trang == 1" class="btn btn-success w-100 ">Hoạt
                                                Động</button>
                                            <button v-else class="btn btn-secondary w-100 ">Tạm Tắt</button>
                                        </td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary " data-bs-toggle="modal"
                                                data-bs-target="#updateModal">Cập nhật</button>
                                            <button class="btn btn-danger " data-bs-toggle="modal"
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
    <!-- Modal Update -->
    <div class="modal fade" id="updateModal" tabindex="-1" aria-labelledby="updateModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Chức Vụ</label>
                        <input type="text" class="form-control mt-2" placeholder="Nhập tên chức vụ">
                    </div>
                    <div class="mb-2">
                        <label>Slug Chức Vụ</label>
                        <input type="text" class="form-control mt-2" placeholder="Slug (tự động từ tên)">
                    </div>
                    <div class="mb-2">
                        <label>Tình Trạng</label>
                        <select class="form-control mt-2">
                            <option value="1" selected>Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button type="button" class="btn btn-primary">Lưu thay đổi</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Delete -->
    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="deleteModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-danger ">
                    <h1 class="modal-title text-white   fs-5" id="deleteModalLabel">Xóa</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button type="button" class="btn btn-danger">Xác nhận xóa</button>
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
        }
    },
    mounted() {
        this.loadDataChucVu();
    },
    methods: {
        loadDataChucVu() {
            axios
                .get('http://127.0.0.1:8000/api/admin/chuc-vu/get-data')
                .then((res) => {
                    this.list_chuc_vu = res.data.data;
                })
        },

    },
}
</script>
<style></style>
