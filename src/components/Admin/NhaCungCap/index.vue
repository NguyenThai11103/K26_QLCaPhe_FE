<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card h-100 radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2"><b>THÊM NHÀ CUNG CẤP</b></h5>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Tên Nhà Cung Cấp</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên nhà cung cấp">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Người Liên Hệ</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên người liên hệ">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Địa Chỉ</label>
                            <textarea class="form-control mt-2" rows="2" placeholder="Nhập địa chỉ"></textarea>
                        </div>
                        <div class="">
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
                <div class="card radius-10 border-top border-0 border-3 border-info">
                    <div class="card-header bg-white text-center">
                        <h5 class="mt-2 mb-2 "><b>DANH SÁCH NHÀ CUNG CẤP</b></h5>
                    </div>
                    <div class="card-body table-responsive">
                        <table class="table table-bordered table-hover mb-0">
                            <thead class="table-primary ">
                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Tên Nhà Cung Cấp</th>
                                    <th>Email</th>
                                    <th>Số Điện Thoại</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="">
                                    <th class="align-middle text-center">1</th>
                                    <td class="align-middle">Công Ty Cà Phê Highlands Supply</td>
                                    <td class="align-middle">contact@highlandssupply.com</td>
                                    <td class="align-middle">0901122334</td>
                                    <td class="align-middle">
                                        <button class="btn btn-success w-100">Hoạt Động</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="">
                                    <th class="align-middle text-center">2</th>
                                    <td class="align-middle">Công Ty Nguyên Liệu Coffee Bean Việt</td>
                                    <td class="align-middle">support@coffeebeanviet.com</td>
                                    <td class="align-middle">0911223344</td>
                                    <td class="align-middle">
                                        <button class="btn btn-secondary w-100">Tạm Khóa</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="">
                                    <th class="align-middle text-center">3</th>
                                    <td class="align-middle">Công Ty Phân Phối Cà Phê Aroma</td>
                                    <td class="align-middle">aroma@gmail.com</td>
                                    <td class="align-middle">0922334455</td>
                                    <td class="align-middle">
                                        <button class="btn btn-success w-100">Hoạt Động</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="">
                                    <th class="align-middle text-center">4</th>
                                    <td class="align-middle">Công Ty Máy Pha Cà Phê Barista Pro</td>
                                    <td class="align-middle">baristapro@gmail.com</td>
                                    <td class="align-middle">0933445566</td>
                                    <td class="align-middle">
                                        <button class="btn btn-success w-100">Hoạt Động</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
                                            data-bs-target="#deleteModal">Xóa</button>
                                    </td>
                                </tr>

                                <tr class="">
                                    <th class="align-middle text-center">5</th>
                                    <td class="align-middle">Công Ty Bao Bì Ly Giấy Coffee Cup</td>
                                    <td class="align-middle">coffeecup@gmail.com</td>
                                    <td class="align-middle">0944556677</td>
                                    <td class="align-middle">
                                        <button class="btn btn-secondary w-100">Tạm Khóa</button>
                                    </td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button class="btn btn-primary" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button class="btn btn-danger" data-bs-toggle="modal"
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
                            <label>Tên Nhà Cung Cấp</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên nhà cung cấp">
                        </div>
                        <div class="mb-2">
                            <label>Email</label>
                            <input type="email" class="form-control mt-2" placeholder="Nhập email">
                        </div>
                        <div class="mb-2">
                            <label>Người Liên Hệ</label>
                            <input type="text" class="form-control mt-2" placeholder="Nhập tên người liên hệ">
                        </div>
                        <div class="mb-2">
                            <label>Số Điện Thoại</label>
                            <input type="tel" class="form-control mt-2" placeholder="Nhập số điện thoại">
                        </div>
                        <div class="mb-2">
                            <label>Địa Chỉ</label>
                            <textarea class="form-control mt-2" rows="2" placeholder="Nhập địa chỉ"></textarea>
                        </div>
                        <div class="">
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
    name: 'NhaCungCap'
}
</script>
<style></style>
