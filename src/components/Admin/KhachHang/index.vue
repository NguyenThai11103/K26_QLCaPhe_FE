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
                                <tr class="align-middle">
                                    <th class="text-center">1</th>
                                    <td>Nguyễn Văn A</td>
                                    <td>nguyenvana@gmail.com</td>
                                    <td class="text-center">0901234567</td>
                                    <td class="text-center">
                                        <button class="btn btn-success  w-100">Hoạt Động</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary w-100">Đã Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="align-middle">
                                    <th class="text-center">2</th>
                                    <td>Trần Thị B</td>
                                    <td>tranthib@gmail.com</td>
                                    <td class="text-center">0912345678</td>
                                    <td class="text-center">
                                        <button class="btn btn-danger w-100">Tạm Tắt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-secondary w-100">Chưa Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-1" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="align-middle">
                                    <th class="text-center">2</th>
                                    <td>Trần Thị B</td>
                                    <td>tranthib@gmail.com</td>
                                    <td class="text-center">0912345678</td>
                                    <td class="text-center">
                                        <button class="btn btn-warning w-100">Tạm Dừng</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-secondary w-100">Chưa Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="align-middle">
                                    <th class="text-center">3</th>
                                    <td>Lê Văn C</td>
                                    <td>levanc@gmail.com</td>
                                    <td class="text-center">0923456789</td>
                                    <td class="text-center">
                                        <button class="btn btn-success w-100">Hoạt Động</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary w-100">Đã Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="align-middle">
                                    <th class="text-center">4</th>
                                    <td>Phạm Thị D</td>
                                    <td>phamthid@gmail.com</td>
                                    <td class="text-center">0934567890</td>
                                    <td class="text-center">
                                        <button class="btn btn-success w-100">Hoạt Động</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary w-100">Đã Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="align-middle">
                                    <th class="text-center">5</th>
                                    <td>Hoàng Văn E</td>
                                    <td>hoangvane@gmail.com</td>
                                    <td class="text-center">0945678901</td>
                                    <td class="text-center">
                                        <button class="btn btn-warning w-100">Tạm Dừng</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-secondary w-100">Chưa Kích Hoạt</button>
                                    </td>
                                    <td class="text-center">
                                        <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                            data-bs-target="#capNhatKhachHangModal">Cập Nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#xoaKhachHangModal">Xóa</button>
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
                            <input type="text" class="form-control mt-2" placeholder="Nhập họ và tên">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Trạng Thái</label>
                            <select class="form-control mt-2">
                                <option value="1">Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Kích Hoạt</label>
                            <select class="form-control mt-2">
                                <option value="1">Đã Kích Hoạt</option>
                                <option value="0">Chưa Kích Hoạt</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                        <button type="button" class="btn btn-primary" data-bs-dismiss="modal">Thêm Mới</button>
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
                            <input type="text" class="form-control mt-2" value="Nguyễn Văn A">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input type="email" class="form-control mt-2" value="nguyenvana@gmail.com">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input type="text" class="form-control mt-2" value="0901234567">
                        </div>
                        <div class="mb-2">
                            <label>Trạng Thái</label>
                            <select class="form-control mt-2">
                                <option selected>Hoạt Động</option>
                                <option>Tạm Tắt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Kích Hoạt</label>
                            <select class="form-control mt-2">
                                <option selected>Đã Kích Hoạt</option>
                                <option>Chưa Kích Hoạt</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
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
                            Bạn có chắc muốn xóa khách hàng <b>Nguyễn Văn A</b> không?
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
