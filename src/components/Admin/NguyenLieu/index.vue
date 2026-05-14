<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white text-center">
                        <h4 class="mt-2 mb-2"><b>THÊM NGUYÊN LIỆU</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Nguyên Liệu</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên nguyên liệu">
                        </div>
                        <div class="mb-2">
                            <label>Đơn Vị Tính</label>
                            <input type="text" class="form-control mt-2" placeholder="Kg, Liter, ...">
                        </div>
                        <div class="mb-2">
                            <label>Số Lượng Tồn</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập số lượng tồn">
                        </div>
                        <div class="mb-2">
                            <label>Mục Cảnh Báo</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập mục cảnh báo">
                        </div>
                        <div class="mb-2">
                            <label>Giá Nhập</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập giá nhập">
                        </div>
                        <div class="mb-2">
                            <label>Nhà Cung Cấp</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn nhà cung cấp --</option>
                                <option value="1">Công Ty A</option>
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
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH NGUYÊN LIỆU</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Nguyên Liệu</th>
                                    <th>Đơn Vị Tính</th>
                                    <th>Số Lượng Tồn</th>
                                    <th>Giá Nhập</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="text-center">
                                    <th class="align-middle">1</th>
                                    <td class="align-middle">Cà Phê Hạt</td>
                                    <td class="align-middle">Kg</td>
                                    <td class="align-middle">50</td>
                                    <td class="align-middle text-end">150,000 VNĐ</td>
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
                                    <td class="align-middle">Sữa Đặc</td>
                                    <td class="align-middle">Lon</td>
                                    <td class="align-middle">30</td>
                                    <td class="align-middle text-end">28,000 VNĐ</td>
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
                                    <td class="align-middle">Sữa Tươi</td>
                                    <td class="align-middle">Hộp</td>
                                    <td class="align-middle">25</td>
                                    <td class="align-middle text-end">35,000 VNĐ</td>
                                    <td class="align-middle">
                                        <button class="btn btn-secondary w-100 btn-sm">Hết</button>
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
                                    <td class="align-middle">Đường Trắng</td>
                                    <td class="align-middle">Kg</td>
                                    <td class="align-middle">40</td>
                                    <td class="align-middle text-end">22,000 VNĐ</td>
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
                                    <td class="align-middle">Trà Đào</td>
                                    <td class="align-middle">Gói</td>
                                    <td class="align-middle">15</td>
                                    <td class="align-middle text-end">85,000 VNĐ</td>
                                    <td class="align-middle">
                                        <button class="btn btn-secondary w-100 btn-sm">Hết</button>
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
                                    <td class="align-middle">Ly Giấy</td>
                                    <td class="align-middle">Cái</td>
                                    <td class="align-middle">500</td>
                                    <td class="align-middle text-end">1,500 VNĐ</td>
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
                <div class="modal-header  bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Nguyên Liệu</label>
                        <input type="text" class="form-control mt-2" placeholder="Nhập tên nguyên liệu">
                </div>
                <div class="mb-2">
                    <label>Đơn Vị Tính</label>
                    <input type="text" class="form-control mt-2" placeholder="Kg, Liter, ...">
                </div>
                <div class="mb-2">
                    <label>Số Lượng Tồn</label>
                    <input type="number" class="form-control mt-2" placeholder="Nhập số lượng tồn">
                </div>
                <div class="mb-2">
                    <label>Mục Cảnh Báo</label>
                    <input type="number" class="form-control mt-2" placeholder="Nhập mục cảnh báo">
                </div>
                <div class="mb-2">
                    <label>Giá Nhập</label>
                    <input type="number" class="form-control mt-2" placeholder="Nhập giá nhập">
                </div>
                <div class="mb-2">
                    <label>Nhà Cung Cấp</label>
                    <select class="form-control mt-2">
                        <option value="">-- Chọn nhà cung cấp --</option>
                        <option value="1">Công Ty A</option>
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
    name: 'NguyenLieu'
}
</script>
<style></style>
