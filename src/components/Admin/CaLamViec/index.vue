<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 radius-10 border-top border-0 border-3 border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>THÊM MỚI CA LÀM VIỆC</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Ca</label>
                            <input type="text" class="form-control mt-2" placeholder="Ví dụ: Ca Sáng">
                        </div>
                        <div class="mb-2">
                            <label>Giờ Bắt Đầu</label>
                            <input type="time" class="form-control mt-2">
                        </div>
                        <div class="mb-2">
                            <label>Giờ Kết Thúc</label>
                            <input type="time" class="form-control mt-2">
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
                        <h4 class="mt-2 mb-2"><b>DANH SÁCH CA LÀM VIỆC</b></h4>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Ca</th>
                                    <th>Giờ Bắt Đầu</th>
                                    <th>Giờ Kết Thúc</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="text-center">
                                    <th class="align-middle">2</th>
                                    <td class="align-middle">Ca Chiều</td>
                                    <td class="align-middle">14:00</td>
                                    <td class="align-middle">22:00</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary " data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger " data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="text-center">
                                    <th class="align-middle">3</th>
                                    <td class="align-middle">Ca Tối</td>
                                    <td class="align-middle">22:00</td>
                                    <td class="align-middle">06:00</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary " data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger " data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="text-center">
                                    <th class="align-middle">4</th>
                                    <td class="align-middle">Ca Full Time</td>
                                    <td class="align-middle">08:00</td>
                                    <td class="align-middle">17:00</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary " data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger " data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="text-center">
                                    <th class="align-middle">5</th>
                                    <td class="align-middle">Ca Part Time</td>
                                    <td class="align-middle">18:00</td>
                                    <td class="align-middle">22:00</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary " data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger " data-bs-toggle="modal"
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

    <!-- Modal Thêm Mới -->
    <div class="modal fade" id="addModal" tabindex="-1" aria-labelledby="addModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="addModalLabel">Thêm Ca Làm Việc</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Ca</label>
                        <input type="text" class="form-control mt-2" placeholder="Ví dụ: Ca Sáng">
                    </div>
                    <div class="mb-2">
                        <label>Giờ Bắt Đầu</label>
                        <input type="time" class="form-control mt-2">
                    </div>
                    <div class="mb-2">
                        <label>Giờ Kết Thúc</label>
                        <input type="time" class="form-control mt-2">
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button type="button" class="btn btn-primary">Thêm Mới</button>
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
                        <label>Tên Ca</label>
                        <input type="text" class="form-control mt-2" placeholder="Ví dụ: Ca Sáng">
                    </div>
                    <div class="mb-2">
                        <label>Giờ Bắt Đầu</label>
                        <input type="time" class="form-control mt-2">
                    </div>
                    <div class="mb-2">
                        <label>Giờ Kết Thúc</label>
                        <input type="time" class="form-control mt-2">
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
    name: 'CaLamViec'
}
</script>

<style></style>
