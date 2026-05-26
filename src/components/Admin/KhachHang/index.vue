<template>
    <div class="container-fluid ">
        <div class="row">
            <div class="col-lg-12 ">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white  ">
                        <div class="d-flex justify-content-between align-items-center">
                            <h5 class="fw-bold  mb-0">DANH SÁCH KHÁCH HÀNG</h5>
                            <button class="btn btn-success" data-bs-toggle="modal"
                                data-bs-target="#themMoiKhachHangModal">
                                <i class="fa-solid fa-plus me-2"></i>Thêm Khách Hàng
                            </button>
                        </div>
                    </div>
                    <div class="card-body">
                        <div class="row mb-3">
                            <div class="col-12">
                                <div class="input-group">
                                    <input type="text" class="form-control" placeholder="Tìm kiếm...">
                                    <button class="btn btn-success" type="button">Tìm kiếm</button>
                                </div>
                            </div>
                        </div>
                        <table class="table table-bordered mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>#</th>
                                    <th>Họ Và Tên</th>
                                    <th>Email</th>
                                    <th>Số Điện Thoại</th>
                                    <th>Trạng Thái</th>
                                    <th>Kích Hoạt</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr v-for="(value, index) in list_Khach_Hang" :key="index" class="align-middle">
                                    <th class="text-center">{{ index + 1 }}</th>
                                    <td>{{ value.ho_va_ten }}</td>
                                    <td>{{ value.email }}</td>
                                    <td class="text-center">{{ value.so_dien_thoai }}</td>
                                    <td class="text-center">
                                        <button v-if="value.tinh_trang == 1" class="btn btn-success w-100">Hoạt Động</button>
                                        <button v-else class="btn btn-secondary w-100">Tạm Tắt</button>
                                    </td>
                                    <td class="text-center">
                                        <button v-if="value.is_active == 1" class="btn btn-info w-100">Đã Kích Hoạt</button>
                                        <button v-else class="btn btn-warning w-100">Chưa Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-info me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal" v-on:click="Object.assign(edit_nhan_vien,value)"><i class="fa-solid fa-pen"></i>Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal" v-on:click="Object.assign(delete_nhan_vien,value)"><i class="fa-solid fa-trash"></i>Xóa</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal fade" id="themMoiKhachHangModal" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-primary text-white">
                        <h5 class="modal-title">Thêm Mới Khách Hàng</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="mb-2">
                            <label>Họ Và Tên</label>
                            <input  type="text" class="form-control mt-2" placeholder="Nhập họ và tên">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input  type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input  type="text" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Trạng Thái</label>
                            <select  class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Kích Hoạt</label>
                            <select  class="form-control mt-2">
                                <option value="1">Đã Kích Hoạt</option>
                                <option value="0">Chưa Kích Hoạt</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                        <button  type="button" class="btn btn-primary" data-bs-dismiss="modal">Thêm Mới</button>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal fade" id="capNhatKhachHangModal" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-primary ">
                        <h5 class="modal-title text-white">Cập Nhật Khách Hàng</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="mb-2">
                            <label>Họ Và Tên</label>
                            <input  type="text" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input  type="email" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input  type="text" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Trạng Thái</label>
                            <select   class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Kích Hoạt</label>
                            <select  class="form-control mt-2">
                                <option value="1">Đã Kích Hoạt</option>
                                <option value="0">Chưa Kích Hoạt</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button  type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal fade" id="xoaKhachHangModal" tabindex="-1" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-danger ">
                        <h5 class="modal-title text-white">Xóa Khách Hàng</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="alert alert-danger mb-0">
                            Bạn có chắc muốn xóa khách hàng này không?
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button  type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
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
            list_Khach_Hang: []
        }
    },
    mounted() {
        this.loadDataKhachHang();
    },
    methods: {
        loadDataKhachHang() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/khach-hang/get-data')
                .then((res) => {
                    this.list_Khach_Hang = res.data.data;
                })
        },
      
        
    },
}
</script>