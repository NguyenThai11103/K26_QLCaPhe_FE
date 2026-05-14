<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>THÊM CÔNG THỨC</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Sản Phẩm</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn sản phẩm --</option>
                                <option value="1">Cà Phê Đen</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Nguyên Liệu</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn nguyên liệu --</option>
                                <option value="1">Cà Phê Hạt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Lượng</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập số lượng">
                        </div>
                        <div class="mb-2">
                            <label>Đơn Vị</label>
                            <input type="text" class="form-control mt-2" placeholder="Gram, Kg, ...">
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card h-100 border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH CÔNG THỨC</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Sản Phẩm</th>
                                    <th>Nguyên Liệu</th>
                                    <th>Số Lượng</th>
                                    <th>Đơn Vị</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="text-center">
                                    <th class="align-middle">1</th>
                                    <td class="align-middle">Cà Phê Đen</td>
                                    <td class="align-middle">Cà Phê Hạt</td>
                                    <td class="align-middle">20</td>
                                    <td class="align-middle">Gram</td>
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
                                    <td class="align-middle">Sữa Đặc</td>
                                    <td class="align-middle">30</td>
                                    <td class="align-middle">ml</td>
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
                                    <td class="align-middle">Sữa Tươi</td>
                                    <td class="align-middle">100</td>
                                    <td class="align-middle">ml</td>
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
                                    <td class="align-middle">Đào Ngâm</td>
                                    <td class="align-middle">2</td>
                                    <td class="align-middle">Miếng</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="text-center">
                                    <th class="align-middle">5</th>
                                    <td class="align-middle">Cappuccino</td>
                                    <td class="align-middle">Sữa Foam</td>
                                    <td class="align-middle">50</td>
                                    <td class="align-middle">ml</td>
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
                                    <td class="align-middle">Kem Phô Mai</td>
                                    <td class="align-middle">80</td>
                                    <td class="align-middle">Gram</td>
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
                            <label>Sản Phẩm</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn sản phẩm --</option>
                                <option value="1">Cà Phê Đen</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Nguyên Liệu</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn nguyên liệu --</option>
                                <option value="1">Cà Phê Hạt</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Lượng</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập số lượng">
                        </div>
                        <div class="mb-2">
                            <label>Đơn Vị</label>
                            <input type="text" class="form-control mt-2" placeholder="Gram, Kg, ...">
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
    name: 'CongThucMon'
}
</script>
<style></style>
