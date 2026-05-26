<template>
    <div class="container-fluid">
        <div class="row g-3">

            <div class="col-12">

                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">

                    <div class="card-header bg-white d-flex justify-content-between align-items-center">

                        <h5 class="mt-2 mb-0">
                            <b>DANH SÁCH HÓA ĐƠN</b>
                        </h5>

                        <button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#createModal">
                            Thêm mới
                        </button>

                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">

                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Mã Hóa Đơn</th>
                                    <th>Bàn</th>
                                    <th>Khách Hàng</th>
                                    <th>Tổng Tiền</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template v-for="(value, index) in list_hoa_don" :key="index">

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ma_hoa_don }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ten_ban }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ho_va_ten }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.tong_tien }}
                                        </td>

                                        <td class="align-middle">

                                            <button v-if="value.tinh_trang == 1" class="btn btn-warning w-100 btn-sm">
                                                Chờ thanh toán
                                            </button>

                                            <button v-else class="btn btn-success w-100 btn-sm">
                                                Đã thanh toán
                                            </button>

                                        </td>

                                        <td class="align-middle d-flex justify-content-center gap-2">

                                            <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>

                                            <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">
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

    <!-- CREATE -->
    <div class="modal fade" id="createModal" tabindex="-1">
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-primary">

                    <h1 class="modal-title text-white fs-5">
                        Thêm mới hóa đơn
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Mã Hóa Đơn</label>

                        <input type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>ID Bàn</label>

                        <input type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>ID Khách Hàng</label>

                        <input type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tổng Tiền</label>

                        <input type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select class="form-control mt-2">
                            <option value="1">Chờ thanh toán</option>
                            <option value="0">Đã thanh toán</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">
                        Đóng
                    </button>

                    <button type="button" class="btn btn-primary" data-bs-dismiss="modal">
                        Xác nhận thêm
                    </button>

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
                        Cập nhật hóa đơn
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Mã Hóa Đơn</label>

                        <input  type="text" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>ID Bàn</label>

                        <input  type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>ID Khách Hàng</label>

                        <input  type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tổng Tiền</label>

                        <input  type="number" class="form-control mt-2">
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select  class="form-control mt-2">
                            <option value="1">Chờ thanh toán</option>
                            <option value="0">Đã thanh toán</option>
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

                    <h1 class="modal-title text-white fs-5">
                        Xóa hóa đơn
                    </h1>

                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>

                </div>

                <div class="modal-body">

                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa hóa đơn này không?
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
import axios from 'axios';

export default {

    data() {
        return {

            list_hoa_don: []
        }
    },

    mounted() {
        this.loadDataHoaDon();
    },

    methods: {

        loadDataHoaDon() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/hoa-don/get-data')
                .then((res) => {

                    this.list_hoa_don = res.data.data || [];

                });

        },


    }

}
</script>

<style></style>