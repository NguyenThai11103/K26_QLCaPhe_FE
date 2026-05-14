<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>THÊM MỚI VOUCHER</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Mã Voucher</label>
                            <input type="text" class="form-control mt-2" placeholder="Ví dụ: SUMMER20">
                        </div>
                        <div class="mb-2">
                            <label>Loại Giảm</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn loại giảm --</option>
                                <option value="1">Phần Trăm</option>
                                <option value="2">Tiền Cố Định</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Giảm Gia</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập số giảm">
                        </div>
                        <div class="mb-2">
                            <label>Ngày Bắt Đầu</label>
                            <input type="date" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Ngày Kết Thúc</label>
                            <input type="date" class="form-control mt-2">
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card  radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-0"><b>DANH SÁCH VOUCHER</b></h4>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Mã Voucher</th>
                                    <th>Loại Giảm</th>
                                    <th>Số Giảm</th>
                                    <th>Ngày Bắt Đầu</th>
                                    <th>Ngày Kết Thúc</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="text-center">
                                    <th class="align-middle">1</th>
                                    <td class="align-middle">SUMMER20</td>
                                    <td class="align-middle">Phần Trăm</td>
                                    <td class="align-middle">20%</td>
                                    <td class="align-middle">01/06/2026</td>
                                    <td class="align-middle">30/08/2026</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal" data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal" data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>
                                 <tr class="text-center">
                                    <th class="align-middle">2</th>
                                    <td class="align-middle">VOUCHER</td>
                                    <td class="align-middle">Phần Trăm</td>
                                    <td class="align-middle">30%</td>
                                    <td class="align-middle">01/08/2026</td>
                                    <td class="align-middle">20/08/2026</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary btn-sm" data-bs-toggle="modal" data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger btn-sm" data-bs-toggle="modal" data-bs-target="#deleteModal">Xóa</button>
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
                            <label>Mã Voucher</label>
                            <input type="text" class="form-control mt-2" placeholder="Ví dụ: SUMMER20">
                        </div>
                        <div class="mb-2">
                            <label>Loại Giảm</label>
                            <select class="form-control mt-2">
                                <option value="">-- Chọn loại giảm --</option>
                                <option value="1">Phần Trăm</option>
                                <option value="2">Tiền Cố Định</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Giảm Gia</label>
                            <input type="number" class="form-control mt-2" placeholder="Nhập số giảm">
                        </div>
                        <div class="mb-2">
                            <label>Ngày Bắt Đầu</label>
                            <input type="date" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Ngày Kết Thúc</label>
                            <input type="date" class="form-control mt-2">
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
                    <div class="modal-header">
                        <h1 class="modal-title fs-5" id="deleteModalLabel">Xóa</h1>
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
    name: 'Voucher'
}
</script>

<style></style>
