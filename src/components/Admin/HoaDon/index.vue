<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-12">
                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH HÓA ĐƠN</b></h4>
                        <button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#createModal">Thêm mới</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Mã hóa đơn</th>
                                    <th>Bàn</th>
                                    <th>Khách hàng</th>
                                    <th>Tổng tiền</th>
                                    <th>Tình trạng</th>
                                    <th>Hành động</th>
                                </tr>
                            </thead>
                            <tbody>
                              <template v-for="(value,index) in list" :key="index">
                                  <tr class="text-center">
                                    <th class="align-middle">{{ index + 1 }}</th>
                                    <td class="align-middle">{{ value.ma_hoa_don }}</td>
                                    <td class="align-middle">{{ value.ten_ban }}</td>
                                    <td class="align-middle">{{ value.ho_va_ten }}</td>
                                    <td class="align-middle">{{ value.tong_tien }}</td>
                                    <td class="align-middle">
                                        <button v-if="value.tinh_trang == 1" class="btn btn-warning w-100">Chờ thanh
                                            toán</button>
                                        <button v-else class="btn btn-success w-100">Đã thanh toán</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        
                                        <button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal" data-bs-target="#deleteModal">Xóa</button>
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

        <!-- Modal Create -->
        <div class="modal fade" id="createModal" tabindex="-1" aria-labelledby="createModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-primary">
                        <h1 class="modal-title text-white fs-5" id="createModalLabel">Thêm Mới Hóa Đơn</h1>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="mb-2">
                            <label>Mã hóa đơn</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Bàn</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Khách Hàng</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Tổng tiền</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Tình Trạng</label>
                            <select class="form-control mt-2">
                                <option value="1" selected>Chờ thanh toán</option>
                                <option value="0">Đã thanh toán</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                        <button type="button" class="btn btn-primary">Xác nhận thêm</button>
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
                            <label>Mã hóa đơn</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Bàn</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Khách Hàng</label>
                            <input type="text" class="form-control mt-2" >
                        </div>
                        <div class="mb-2">
                            <label>Tổng tiền</label>
                            <input type="text" class="form-control mt-2" >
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
            list: [],
        }
    },
    mounted() {
        this.loadDataHoaDon();
    },
    methods: {
        loadDataHoaDon() {
            axios
                .get('http://127.0.0.1:8000/api/admin/hoa-don/get-data')
                .then((res) => {
                    this.list = res.data.data;
                })
        },

    },
}
</script>

<style></style>
