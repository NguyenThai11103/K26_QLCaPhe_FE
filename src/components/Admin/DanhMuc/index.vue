<template>


    <div class="row g-3">
        <div class="col-12 col-lg-4">
            <div class="card h-100 radius-10 border-top border-0 border-3 border-info shadow-sm">
                <div class="card-header bg-white">
                    <h4 class="mt-2 mb-2"><b>THÊM MỚI DANH MỤC</b></h4>
                </div>
                <div class="card-body">
                    <div class="mb-2">
                        <label>Tên Danh Mục</label>
                        <input type="text" class="form-control mt-2" placeholder="Nhập tên danh mục">
                    </div>
                    <div class="mb-2">
                        <label>Slug Danh Mục</label>
                        <input type="text" class="form-control mt-2" placeholder="nhap-slug-danh-muc">
                    </div>
                    <div class="mb-2">
                        <label>Icon Danh Mục</label>
                        <input type="text" class="form-control mt-2"
                            placeholder="Ví dụ: &lt;i class='fa-solid fa-mug-hot'&gt;&lt;/i&gt;">
                    </div>
                    <div class="mb-2">
                        <label>Tình trạng</label>
                        <select class="form-control mt-2">
                            <option value="0">Tạm Tắt</option>
                            <option value="1" selected>Hiển Thị</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Danh Mục Cha</label>
                        <select class="form-control mt-2">
                            <option value="0" selected>Không có</option>
                            <option value="1">Món Chính</option>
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
                <div class="card-header ">
                    <h4 class="mt-2 mb-0"><b>DANH SÁCH DANH MỤC</b></h4>
                </div>
                <div class="card-body table-responsive">
                    <table class="table table-bordered table-hover mb-0 ">
                        <thead class="table-primary ">
                            <tr class="text-center">
                                <th>STT</th>
                                <th>Tên Danh Mục</th>
                                <th>Slug Danh Mục</th>
                                <th>Icon</th>
                                <th>Tình Trạng</th>
                                <th>Danh Mục Cha</th>
                                <th>Action</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr class="text-center">
                                <th class="align-middle">1</th>
                                <td class="align-middle">Bánh Ngọt</td>
                                <td class="align-middle">banh-ngot</td>
                                <td class="align-middle"><i class="fa-solid fa-cake-candles fa-lg"></i></td>
                                <td class="align-middle"><button class="btn btn-success w-100">Hiển thị</button></td>
                                <td class="align-middle">Không có</td>
                                <td class="align-middle d-flex justify-content-center">
                                    <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                        data-bs-target="#capnhatDM">Cập nhật</button>
                                    <button class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#delModal">Xóa</button>
                                </td>
                            </tr>

                            <tr class="text-center">
                                <th class="align-middle">2</th>
                                <td class="align-middle">Trà Sữa</td>
                                <td class="align-middle">tra-sua</td>
                                <td class="align-middle"><i class="fa-solid fa-glass-water fa-lg"></i></td>
                                <td class="align-middle"><button class="btn btn-success w-100">Hiển thị</button></td>
                                <td class="align-middle">Không có</td>
                                <td class="align-middle d-flex justify-content-center">
                                    <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                        data-bs-target="#capnhatDM">Cập nhật</button>
                                    <button class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#delModal">Xóa</button>
                                </td>
                            </tr>

                            <tr class="text-center">
                                <th class="align-middle">3</th>
                                <td class="align-middle">Cà Phê</td>
                                <td class="align-middle">ca-phe</td>
                                <td class="align-middle"><i class="fa-solid fa-mug-saucer fa-lg"></i></td>
                                <td class="align-middle"><button class="btn btn-secondary w-100">Ẩn</button></td>
                                <td class="align-middle">Không có</td>
                                <td class="align-middle d-flex justify-content-center">
                                    <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                        data-bs-target="#capnhatDM">Cập nhật</button>
                                    <button class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#delModal">Xóa</button>
                                </td>
                            </tr>

                            <tr class="text-center">
                                <th class="align-middle">4</th>
                                <td class="align-middle">Đồ Ăn Nhanh</td>
                                <td class="align-middle">do-an-nhanh</td>
                                <td class="align-middle"><i class="fa-solid fa-burger fa-lg"></i></td>
                                <td class="align-middle"><button class="btn btn-success w-100">Hiển thị</button></td>
                                <td class="align-middle">Không có</td>
                                <td class="align-middle d-flex justify-content-center">
                                    <button class="btn btn-primary me-2" data-bs-toggle="modal"
                                        data-bs-target="#capnhatDM">Cập nhật</button>
                                    <button class="btn btn-danger" data-bs-toggle="modal"
                                        data-bs-target="#delModal">Xóa</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
        <!-- modal update -->
        <div class="modal fade" id="capnhatDM" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-primary ">
                        <h1 class="modal-title text-white fs-5" id="exampleModalLabel">Cập nhật Danh Mục</h1>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="mb-2">
                            <label>Tên Danh Mục</label>
                            <input type="text" class="form-control mt-2" value="Đồ Uống">
                        </div>
                        <div class="mb-2">
                            <label>Slug Danh Mục</label>
                            <input type="text" class="form-control mt-2" value="do-uong">
                        </div>
                        <div class="mb-2">
                            <label>Icon Danh Mục</label>
                            <input type="text" class="form-control mt-2"
                                value="&lt;i class='fa-solid fa-mug-hot'&gt;&lt;/i&gt;">
                        </div>
                        <div class="mb-2">
                            <label>Tình trạng</label>
                            <select class="form-control mt-2">
                                <option value="0">Tạm Tắt</option>
                                <option value="1" selected>Hiển Thị</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Danh Mục Cha</label>
                            <select class="form-control mt-2">
                                <option value="0" selected>Không có</option>
                                <option value="1">Món Chính</option>
                            </select>
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="button" class="btn btn-primary" data-bs-dismiss="modal">Cập nhật</button>
                    </div>
                </div>
            </div>
        </div>
        <!-- modal delete -->
        <div class="modal fade" id="delModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header bg-danger ">
                        <h1 class="modal-title text-white fs-5" id="exampleModalLabel">Xóa Danh Mục</h1>
                        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                    </div>
                    <div class="modal-body">
                        <div class="alert alert-danger" role="alert">
                            Bạn có chắc muốn xóa <b class="text-danger">Đồ Uống</b> này không?
                        </div>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                        <button type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
