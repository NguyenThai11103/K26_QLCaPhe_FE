<template>
    <div class="container-fluid">
        <div class="row g-3">
            <!-- THÊM MỚI -->
            <div class="col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>THÊM CA LÀM VIỆC</b>
                        </h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Ca</label>
                            <input  type="text" class="form-control mt-2"
                                placeholder="Ví dụ: Ca Sáng" />
                        </div>
                        <div class="mb-2">
                            <label>Giờ Bắt Đầu</label>
                            <input  type="time" class="form-control mt-2" />
                        </div>
                        <div class="mb-2">
                            <label>Giờ Kết Thúc</label>
                            <input  type="time" class="form-control mt-2" />
                        </div>
                        <div>
                            <label>Tình Trạng</label>
                            <select  class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button  class="btn btn-primary">
                            Thêm Ca Làm
                        </button>
                    </div>
                </div>
            </div>
            <!-- DANH SÁCH -->
            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white">
                        <h5 class="mt-2 mb-2">
                            <b>DANH SÁCH CA LÀM</b>
                        </h5>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Ca</th>
                                    <th>Giờ Bắt Đầu</th>
                                    <th>Giờ Kết Thúc</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value, index) in list_ca" :key="index">
                                    <tr class="text-center">
                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>
                                        <td class="align-middle">
                                            {{ value.ten_ca }}
                                        </td>
                                        <td class="align-middle">
                                            {{ value.gio_bat_dau }}
                                        </td>
                                        <td class="align-middle">
                                            {{ value.gio_ket_thuc }}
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
                                            <button  class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>
                                            <button  class="btn btn-danger"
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
                    <h1 class="modal-title text-white fs-5">Cập nhật ca làm</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Ca</label>
                        <input  type="text" class="form-control mt-2" />
                    </div>
                    <div class="mb-2">
                        <label>Giờ Bắt Đầu</label>
                        <input  type="time" class="form-control mt-2" />
                    </div>
                    <div class="mb-2">
                        <label>Giờ Kết Thúc</label>
                        <input  type="time" class="form-control mt-2" />
                    </div>
                    <div class="mb-2">
                        <label>Tình Trạng</label>
                        <select  class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>
                    <button  type="button" class="btn btn-primary" data-bs-dismiss="modal">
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
                    <h1 class="modal-title text-white fs-5">Xóa ca làm</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa ca làm này không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>
                    <button  type="button" class="btn btn-danger" data-bs-dismiss="modal">
                        Xác nhận xóa
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
import axios from "axios";

export default {
    data() {
        return {
            list_ca: []

        };
    },

    mounted() {
        this.loadDataCaLam();
    },

    methods: {
        loadDataCaLam() {
            axios
                .get("https://bek26.deloydz.io.vn/api/admin/ca-lam-viec/get-data")
                .then((res) => {
                    this.list_ca = res.data.data;
                });
        }

    },
};
</script>

<style></style>
