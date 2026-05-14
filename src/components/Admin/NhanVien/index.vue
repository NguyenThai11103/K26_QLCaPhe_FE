<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2"><b>THÊM MỚI NHÂN VIÊN</b></h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label >Họ và Tên</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập vào họ và tên">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Mật Khẩu</label>
                            <input type="password" class="form-control mt-2" placeholder="Nhập mật khẩu">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Chức Vụ</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn chức vụ --</option>
                                <option value="1">Quản Lý</option>
                                <option value="2">Nhân Viên</option>
                            </select>
                        </div>
                        <div >
                            <label>Tình Trạng</label>
                            <select class="form-control mt-2">
                                <option value="1" selected>Hoạt Động</option>
                                <option value="0">Tạm Tắt</option>
                            </select>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Nhân Viên</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2"><b>DANH SÁCH NHÂN VIÊN</b></h5>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Họ và Tên</th>
                                    <th>Email</th>
                                    <th>Số Điện Thoại</th>
                                    <th>Chức Vụ</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <th class="align-middle text-center">1</th>
                                    <td class="align-middle">Nguyễn Văn A</td>
                                    <td class="align-middle">nguyenvana@example.com</td>
                                    <td class="align-middle">0912345678</td>
                                    <td class="align-middle">Quản Lý</td>
                                    <td class="align-middle"><button class="btn btn-success w-100 btn-sm">Hoạt
                                            Động</button></td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr>
                                    <th class="align-middle text-center">2</th>
                                    <td class="align-middle">Trần Thị B</td>
                                    <td class="align-middle">tranthib@example.com</td>
                                    <td class="align-middle">0987654321</td>
                                    <td class="align-middle">Nhân Viên</td>
                                    <td class="align-middle"><button class="btn btn-warning w-100 btn-sm">Tạm
                                            Dừng</button></td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr>
                                    <th class="align-middle text-center">3</th>
                                    <td class="align-middle">Nguyễn Văn C</td>
                                    <td class="align-middle">nguyenvanc@example.com</td>
                                    <td class="align-middle">0912345678</td>
                                    <td class="align-middle">Quản Lý</td>
                                    <td class="align-middle">
                                        <button class="btn btn-success w-100 btn-sm">Hoạt Động</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr>
                                    <th class="align-middle text-center">4</th>
                                    <td class="align-middle">Lê Thị D</td>
                                    <td class="align-middle">lethid@example.com</td>
                                    <td class="align-middle">0977888999</td>
                                    <td class="align-middle">Nhân Viên</td>
                                    <td class="align-middle">
                                        <button class="btn btn-warning w-100 btn-sm">Tạm Dừng</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr >
                                    <th class="align-middle text-center">5</th>
                                    <td class="align-middle">Phạm Văn E</td>
                                    <td class="align-middle">phamvane@example.com</td>
                                    <td class="align-middle">0933555777</td>
                                    <td class="align-middle">Admin</td>
                                    <td class="align-middle">
                                        <button class="btn btn-success w-100 btn-sm">Hoạt Động</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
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
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật nhân viên</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Họ và Tên</label>
                        <input type="text" class="form-control mt-2" placeholder="Nhập vào họ và tên">
                    </div>
                    <div class="mb-2">
                        <label>Email</label>
                        <input type="email" class="form-control mt-2" placeholder="Nhập email">
                    </div>
                    <div class="mb-2">
                        <label>Mật Khẩu</label>
                        <input type="password" class="form-control mt-2" placeholder="Nhập mật khẩu">
                    </div>
                    <div class="mb-2">
                        <label>Số Điện Thoại</label>
                        <input type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                    </div>
                    <div class="mb-2">
                        <label>Chức Vụ</label>
                        <select class="form-control mt-2">
                            <option value="">-- Chọn chức vụ --</option>
                            <option value="1">Quản Lý</option>
                            <option value="2">Nhân Viên</option>
                        </select>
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
                    <h1 class="modal-title text-white fs-5" id="deleteModalLabel">Xóa nhân viên</h1>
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
export default {
    name: 'NhanVien'
}
</script>
<style></style>
