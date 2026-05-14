<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white py-3">
                        <h5 class="mt-2 mb-0 fw-bold">THÊM MỚI SẢN PHẨM</h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Sản Phẩm</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên sản phẩm">
                        </div>
                        <div class="mb-2">
                            <label>Danh Mục</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn danh mục --</option>
                                <option value="1">Đồ Uống</option>
                                <option value="2">Món Ăn</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Giá Bán</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập giá bán">
                        </div>
                        <div class="mb-2">
                            <label>Kích Thước</label>
                            <input type="text" class="form-control mt-2" placeholder="Vừa, Lớn, ...">
                        </div>
                        <div class="mb-2">
                            <label>Mô Tả</label>
                            <textarea class="form-control mt-2" rows="3" placeholder="Nhập mô tả sản phẩm"></textarea>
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
                <div class="card border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb--2"><b>DANH SÁCH SẢN PHẨM</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>#</th>
                                    <th>Tên Sản Phẩm</th>
                                    <th>Danh Mục</th>
                                    <th>Giá Bán</th>
                                    <th>Kích Thước</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="text-center">
                                    <th class="align-middle">1</th>
                                    <td class="align-middle">Cà Phê Đen</td>
                                    <td class="align-middle">Đồ Uống</td>
                                    <td class="align-middle">25,000 VNĐ</td>
                                    <td class="align-middle">Vừa</td>
                                    <td class="align-middle"><button class="btn btn-success w-100 btn-sm">Hoạt
                                            Động</button></td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                <tr class="text-center">
                                    <th class="align-middle">2</th>
                                    <td class="align-middle">Cà Phê Sữa</td>
                                    <td class="align-middle">Đồ Uống</td>
                                    <td class="align-middle">30,000 VNĐ</td>
                                    <td class="align-middle">Vừa</td>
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

                                <tr class="text-center">
                                    <th class="align-middle">3</th>
                                    <td class="align-middle">Bạc Xỉu</td>
                                    <td class="align-middle">Đồ Uống</td>
                                    <td class="align-middle">35,000 VNĐ</td>
                                    <td class="align-middle">Lớn</td>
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

                                <tr class="text-center">
                                    <th class="align-middle">4</th>
                                    <td class="align-middle">Trà Đào Cam Sả</td>
                                    <td class="align-middle">Trà</td>
                                    <td class="align-middle">40,000 VNĐ</td>
                                    <td class="align-middle">Lớn</td>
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

                                <tr class="text-center">
                                    <th class="align-middle">5</th>
                                    <td class="align-middle">Matcha Latte</td>
                                    <td class="align-middle">Đồ Uống</td>
                                    <td class="align-middle">45,000 VNĐ</td>
                                    <td class="align-middle">Vừa</td>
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

                                <tr class="text-center">
                                    <th class="align-middle">6</th>
                                    <td class="align-middle">Bánh Tiramisu</td>
                                    <td class="align-middle">Bánh Ngọt</td>
                                    <td class="align-middle">50,000 VNĐ</td>
                                    <td class="align-middle">1 phần</td>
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
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                            <label>Tên Sản Phẩm</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên sản phẩm">
                        </div>
                        <div class="mb-2">
                            <label>Danh Mục</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn danh mục --</option>
                                <option value="1">Đồ Uống</option>
                                <option value="2">Món Ăn</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Giá Bán</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập giá bán">
                        </div>
                        <div class="mb-2">
                            <label>Kích Thước</label>
                            <input type="text" class="form-control mt-2" placeholder="Vừa, Lớn, ...">
                        </div>
                        <div class="mb-2">
                            <label>Mô Tả</label>
                            <textarea class="form-control mt-2" rows="3" placeholder="Nhập mô tả sản phẩm"></textarea>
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
export default {
    name: 'SanPham'
}
</script>
<style></style>
