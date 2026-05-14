<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card radius-10 border-top border-0 border-3 border-info ">
                    <div class="card-header bg-white ">
                        <h4 class="mt-2 mb-2"><b>THÊM KHU VỰC</b></h4>
                    </div>
                    <div class="card-body">
                        <div class=" mt-2 mb-3">
                            <label>Tên Khu Vực</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên khu vực">
                        </div>
                        <div class=" mt-2 mb-3">
                            <label>Mô Tả</label>
                            <textarea class="form-control mt-2" rows="3" placeholder="Nhập mô tả khu vực"></textarea>
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button class="btn btn-primary">Thêm Mới</button>
                    </div>
                </div>
            </div>

            <div class="col-12 col-lg-8">
                <div class="card border-top border-0 border-3 border-info">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb-2"><b>DANH SÁCH KHU VỰC</b></h4>
                        <button class="btn btn-success"><i class="fa-regular fa-file-excel"></i> Xuất Excel</button>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Khu Vực</th>
                                    <th>Mô Tả</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="">
                                    <th class="align-middle text-center">1</th>
                                    <td class="align-middle">Tầng 1</td>
                                    <td class="align-middle">Khu vực tầng trệt, không gian mở</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">
                                            Cập nhật
                                        </button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">
                                            Xóa
                                        </button>
                                    </td>
                                    </tr>

                                    <tr class="">
                                        <th class="align-middle text-center">2</th>
                                        <td class="align-middle">Tầng 2</td>
                                        <td class="align-middle">Khu vực tầng 2, có điều hòa</td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>
                                            <button class="btn btn-danger" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">
                                                Xóa
                                            </button>
                                        </td>
                                    </tr>

                                    <tr class="">
                                        <th class="align-middle text-center">3</th>
                                        <td class="align-middle">Sân vườn</td>
                                        <td class="align-middle">Khu vực ngoài trời, nhiều cây xanh</td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>
                                            <button class="btn btn-danger" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">
                                                Xóa
                                            </button>
                                        </td>
                                    </tr>

                                    <tr class="">
                                        <th class="align-middle text-center">4</th>
                                        <td class="align-middle">Phòng VIP 1</td>
                                        <td class="align-middle">Phòng riêng sang trọng 1</td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>
                                            <button class="btn btn-danger" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">
                                                Xóa
                                            </button>
                                        </td>
                                    </tr>

                                    <tr class="">
                                        <th class="align-middle text-center">5</th>
                                        <td class="align-middle">Phòng VIP 2</td>
                                        <td class="align-middle">Phòng riêng sang trọng 2</td>
                                        <td class="align-middle d-flex justify-content-center gap-2">
                                            <button class="btn btn-primary" data-bs-toggle="modal"
                                                data-bs-target="#updateModal">
                                                Cập nhật
                                            </button>
                                            <button class="btn btn-danger" data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">
                                                Xóa
                                            </button>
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
                    <div class=" mt-2 mb-3">
                            <label>Tên Khu Vực</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên khu vực">
                        </div>
                        <div class=" mt-2 mb-3">
                            <label>Mô Tả</label>
                            <textarea class="form-control mt-2" rows="3" placeholder="Nhập mô tả khu vực"></textarea>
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
    name: 'KhuVucBan'
}
</script>
<style></style>
