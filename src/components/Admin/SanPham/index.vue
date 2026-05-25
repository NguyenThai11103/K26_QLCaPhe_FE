<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-lg-12">
                <div class="card border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white d-flex justify-content-between align-items-center">
                        <h4 class="mt-2 mb--2"><b>DANH SÁCH SẢN PHẨM</b></h4>
                        <button class="btn btn-success" data-bs-toggle="modal"
                                data-bs-target="#createModal">
                                <i class="fa-solid fa-plus me-2"></i>Thêm Sản Phẩm
                            </button>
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
                                    <th>Hình Ảnh</th>
                                    <th>Mô Tả</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>
                            </thead>
                            <tbody>
                                <template v-for="(value, index) in list_san_pham" :key="index">
                                    <tr class="text-center align-middle">
                                        <th >{{ index + 1 }}</th>
                                        <td >{{ value.ten_san_pham }}</td>
                                        <td >{{ value.ten_danh_muc }}</td>
                                        <td >{{ value.gia_ban }}</td>
                                        <td >{{ value.kich_thuoc }}</td>
                                        <td >
                                            <img :src="value.hinh_anh"  width="50" height="50" style="object-fit: cover;">
                                        </td>
                                        <td>{{ value.mo_ta }}</td>
                                        <td>
                                            <button v-if="value.tinh_trang == 1"
                                                class="btn btn-success w-100 btn-sm">Hoạt Động</button>
                                            <button v-else class="btn btn-secondary w-100 btn-sm">Tạm Tắt</button>
                                        </td>
                                        <td class="text-nowrap">
                                            <button @click="edit_san_pham = Object.assign({}, value); index_edit = index" class="btn btn-primary me-2 " data-bs-toggle="modal"
                                                data-bs-target="#updateModal">Cập nhật</button>
                                            <button @click="index_delete = index" class="btn btn-danger " data-bs-toggle="modal"
                                                data-bs-target="#deleteModal">Xóa</button>
                                        </td>
                                    </tr>
                                </template>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="modal fade" id="createModal" tabindex="-1" aria-labelledby="createModalLabel" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="createModalLabel">Thêm mới sản phẩm</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Sản Phẩm</label>
                        <input v-model="create_san_pham.ten_san_pham" type="text" class="form-control mt-2" placeholder="Nhập tên sản phẩm">
                    </div>
                    <div class="mb-2">
                        <label>Danh Mục</label>
                        <select v-model="create_san_pham.ten_danh_muc" class="form-control mt-2">
                            <option value="">-- Chọn danh mục --</option>
                            <option value="Đồ Uống">Đồ Uống</option>
                            <option value="Món Ăn">Món Ăn</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Giá Bán</label>
                        <input v-model="create_san_pham.gia_ban" type="number" class="form-control mt-2" placeholder="Nhập giá bán">
                    </div>
                    <div class="mb-2">
                        <label>Hình Ảnh (URL)</label>
                        <input v-model="create_san_pham.hinh_anh" type="text" class="form-control mt-2" placeholder="Nhập đường dẫn hình ảnh">
                    </div>
                    <div class="mb-2">
                        <label>Kích Thước</label>
                        <input v-model="create_san_pham.kich_thuoc" type="text" class="form-control mt-2" placeholder="Vừa, Lớn, ...">
                    </div>
                    <div class="mb-2">
                        <label>Mô Tả</label>
                        <textarea v-model="create_san_pham.mo_ta" class="form-control mt-2" rows="3" placeholder="Nhập mô tả sản phẩm"></textarea>
                    </div>
                    <div class="mb-2">
                        <label>Tình Trạng</label>
                        <select v-model="create_san_pham.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="themSanPhamTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Thêm Mới</button>
                </div>
            </div>
        </div>
    </div>
    <div class="modal fade" id="updateModal" tabindex="-1" aria-labelledby="updateModalLabel" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header bg-primary ">
                    <h1 class="modal-title text-white fs-5" id="updateModalLabel">Cập nhật sản phẩm</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                 <div class="modal-body">
                    <div class="mb-2">
                        <label>Tên Sản Phẩm</label>
                        <input v-model="edit_san_pham.ten_san_pham" type="text" class="form-control mt-2" placeholder="Nhập tên sản phẩm">
                    </div>
                    <div class="mb-2">
                        <label>Danh Mục</label>
                        <select v-model="edit_san_pham.ten_danh_muc" class="form-control mt-2">
                            <option value="Đồ Uống">Đồ Uống</option>
                            <option value="Món Ăn">Món Ăn</option>
                        </select>
                    </div>
                    <div class="mb-2">
                        <label>Giá Bán</label>
                        <input v-model="edit_san_pham.gia_ban" type="number" class="form-control mt-2" placeholder="Nhập giá bán">
                    </div>
                    <div class="mb-2">
                        <label>Hình Ảnh (URL)</label>
                        <input v-model="edit_san_pham.hinh_anh" type="text" class="form-control mt-2" placeholder="Nhập đường dẫn hình ảnh">
                    </div>
                    <div class="mb-2">
                        <label>Kích Thước</label>
                        <input v-model="edit_san_pham.kich_thuoc" type="text" class="form-control mt-2" placeholder="Vừa, Lớn, ...">
                    </div>
                    <div class="mb-2">
                        <label>Mô Tả</label>
                        <textarea v-model="edit_san_pham.mo_ta" class="form-control mt-2" rows="3" placeholder="Nhập mô tả sản phẩm"></textarea>
                    </div>
                    <div class="mb-2">
                        <label>Tình Trạng</label>
                        <select v-model="edit_san_pham.tinh_trang" class="form-control mt-2">
                            <option value="1">Hoạt Động</option>
                            <option value="0">Tạm Tắt</option>
                        </select>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="suaSanPhamTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
                </div>
            </div>
        </div>
    </div>

    <div class="modal fade" id="deleteModal" tabindex="-1" aria-labelledby="deleteModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header bg-danger ">
                    <h1 class="modal-title text-white fs-5" id="deleteModalLabel">Xóa</h1>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <div class="alert alert-danger" role="alert">
                        Bạn có chắc chắn muốn xóa sản phẩm này không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="xoaSanPhamTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios';
export default {
    data() {
        return {
            list_san_pham: [],
            create_san_pham: {
                tinh_trang: 1,
                ten_danh_muc: ''
            },
            edit_san_pham: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadDataSanPham();
    },
    methods: {
        loadDataSanPham() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/san-pham/get-data')
                .then((res) => {
                    this.list_san_pham = res.data.data;
                })
        },
        themSanPhamTinh() {
            this.list_san_pham.push({ ...this.create_san_pham });
            alert("Thêm sản phẩm thành công!");
            this.create_san_pham = { tinh_trang: 1, ten_danh_muc: '' };
        },
        suaSanPhamTinh() {
            if (this.index_edit !== -1) {
                this.list_san_pham[this.index_edit] = { ...this.edit_san_pham };
                alert("Cập nhật sản phẩm thành công!");
                this.index_edit = -1;
            }
        },
        xoaSanPhamTinh() {
            if (this.index_delete !== -1) {
                this.list_san_pham.splice(this.index_delete, 1);
                alert("Xóa sản phẩm thành công!");
                this.index_delete = -1;
            }
        }
    },
}
</script>
<style></style>