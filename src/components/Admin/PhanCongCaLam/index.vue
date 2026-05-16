<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>PHÂN CÔNG CA LÀM</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Nhân Viên</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn nhân viên --</option>
                                <option value="1">Nguyễn Văn A</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Ca Làm Việc</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn ca làm việc --</option>
                                <option value="1">Ca Sáng</option>
                                <option value="2">Ca Chiều</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Ghi Chú</label>
                            <textarea class="form-control mt-2" rows="3" placeholder="Nhập ghi chú"></textarea>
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
                        <button class="btn btn-primary">Phân Công</button>
                    </div>
                </div>
            </div>

            <div class=" col-lg-8">
                <div class="card  radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH PHÂN CÔNG</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Nhân Viên</th>
                                    <th>Ca Làm Việc</th>
                                    <th>Ghi Chú</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value, index) in list_phan_cong" :key="index">
                                    <tr class="text-center">
                                        <th class="align-middle">{{ index + 1 }}</th>
                                        <td class="align-middle">{{ value.ho_va_ten }}</td>
                                        <td class="align-middle">{{ value.ten_ca }}</td>
                                        <td class="align-middle">{{ value.ghi_chu }}</td>
                                        <td class="align-middle">
                                            <button v-if="value.tinh_trang == 1" class="btn btn-success w-100 btn-sm">Hoạt
                                                Động</button>
                                            <button v-else class="btn btn-secondary w-100 btn-sm">Tạm Tắt</button>
                                        </td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">Cập nhật</button>
                                            <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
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
                        <label>Nhân Viên</label>
                        <select class="form-control mt-2">
                            <option value="">-- Chọn nhân viên --</option>
                            <option value="1">Nguyễn Văn A</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Ca Làm Việc</label>
                        <select class="form-control mt-2">
                            <option value="">-- Chọn ca làm việc --</option>
                            <option value="1">Ca Sáng</option>
                            <option value="2">Ca Chiều</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Ghi Chú</label>
                        <textarea class="form-control mt-2" rows="3" placeholder="Nhập ghi chú"></textarea>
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
            list_phan_cong: [],
        }
    },
    mounted() {
        this.loadDataPhanCong();
    },
    methods: {
        loadDataPhanCong() {
            axios
                .get('http://127.0.0.1:8000/api/admin/phan-cong-ca-lam/get-data')
                .then((res) => {
                    this.list_phan_cong = res.data.data;
                })
        },

    },
}
</script>
<style></style>
