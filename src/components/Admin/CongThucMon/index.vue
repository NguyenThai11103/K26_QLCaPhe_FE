<template>
    <div class="container-fluid">
        <div class="row g-3">
            <div class="col-12 col-lg-4">
                <div class="card border-0 border-top border-3  border-info shadow-sm">
                    <div class="card-header bg-white">
                        <h4 class="mt-2 mb-2"><b>THÊM CÔNG THỨC</b></h4>
                    </div>
                    <div class="card-body">
                        <div class="mb-2">
                            <label>Sản Phẩm</label>
                            <select v-model="create_cong_thuc.ten_san_pham" class="form-control mt-2">
                                <option value="">-- Chọn sản phẩm --</option>
                                <option value="Cà Phê Đen">Cà Phê Đen</option>
                                <option value="Cà Phê Sữa">Cà Phê Sữa</option>
                                <option value="Bạc Xỉu">Bạc Xỉu</option>
                                <option value="Trà Đào Cam Sả">Trà Đào Cam Sả</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Nguyên Liệu</label>
                            <select v-model="create_cong_thuc.ten_nguyen_lieu" class="form-control mt-2">
                                <option value="">-- Chọn nguyên liệu --</option>
                                <option value="Cà Phê Hạt">Cà Phê Hạt</option>
                                <option value="Sữa Đặc">Sữa Đặc</option>
                                <option value="Sữa Tươi">Sữa Tươi</option>
                                <option value="Đào Ngâm">Đào Ngâm</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Lượng</label>
                            <input v-model="create_cong_thuc.so_luong" type="number" class="form-control mt-2" placeholder="Nhập số lượng">
                        </div>
                        <div class="mb-2">
                            <label>Đơn Vị</label>
                            <input v-model="create_cong_thuc.don_vi" type="text" class="form-control mt-2" placeholder="Gram, Kg, ...">
                        </div>
                    </div>
                    <div class="card-footer text-end">
                        <button @click="themTinh()" class="btn btn-primary">Thêm Mới</button>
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
                                <tr v-for="(value, index) in list_cong_thuc" :key="index" class="text-center">
                                    <th class="align-middle">{{ index + 1 }}</th>
                                    <td class="align-middle">{{ value.ten_san_pham }}</td>
                                    <td class="align-middle">{{ value.ten_nguyen_lieu }}</td>
                                    <td class="align-middle">{{ value.so_luong }}</td>
                                    <td class="align-middle">{{ value.don_vi }}</td>
                                    <td class="align-middle d-flex justify-content-center gap-2">
                                        <button @click="edit_cong_thuc = Object.assign({}, value); index_edit = index" class="btn btn-primary btn-sm" data-bs-toggle="modal"
                                            data-bs-target="#updateModal">Cập nhật</button>
                                        <button @click="index_delete = index" class="btn btn-danger btn-sm" data-bs-toggle="modal"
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
                            <select v-model="edit_cong_thuc.ten_san_pham" class="form-control mt-2">
                                <option value="">-- Chọn sản phẩm --</option>
                                <option value="Cà Phê Đen">Cà Phê Đen</option>
                                <option value="Cà Phê Sữa">Cà Phê Sữa</option>
                                <option value="Bạc Xỉu">Bạc Xỉu</option>
                                <option value="Trà Đào Cam Sả">Trà Đào Cam Sả</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Nguyên Liệu</label>
                            <select v-model="edit_cong_thuc.ten_nguyen_lieu" class="form-control mt-2">
                                <option value="">-- Chọn nguyên liệu --</option>
                                <option value="Cà Phê Hạt">Cà Phê Hạt</option>
                                <option value="Sữa Đặc">Sữa Đặc</option>
                                <option value="Sữa Tươi">Sữa Tươi</option>
                                <option value="Đào Ngâm">Đào Ngâm</option>
                            </select>
                        </div>
                        <div class="mb-2">
                            <label>Số Lượng</label>
                            <input v-model="edit_cong_thuc.so_luong" type="number" class="form-control mt-2" placeholder="Nhập số lượng">
                        </div>
                        <div class="mb-2">
                            <label>Đơn Vị</label>
                            <input v-model="edit_cong_thuc.don_vi" type="text" class="form-control mt-2" placeholder="Gram, Kg, ...">
                        </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="suaTinh()" type="button" class="btn btn-primary" data-bs-dismiss="modal">Lưu thay đổi</button>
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
                        Bạn có chắc chắn muốn xóa không?
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Đóng</button>
                    <button @click="xoaTinh()" type="button" class="btn btn-danger" data-bs-dismiss="modal">Xác nhận xóa</button>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
import axios from 'axios';
export default {
    name: 'CongThucMon',
    data() {
        return {
            list_cong_thuc: [
                { ten_san_pham: 'Cà Phê Đen', ten_nguyen_lieu: 'Cà Phê Hạt', so_luong: 20, don_vi: 'Gram' },
                { ten_san_pham: 'Cà Phê Sữa', ten_nguyen_lieu: 'Sữa Đặc', so_luong: 30, don_vi: 'ml' },
                { ten_san_pham: 'Bạc Xỉu', ten_nguyen_lieu: 'Sữa Tươi', so_luong: 100, don_vi: 'ml' },
            ],
            create_cong_thuc: {
                ten_san_pham: '',
                ten_nguyen_lieu: '',
                so_luong: 0,
                don_vi: ''
            },
            edit_cong_thuc: {},
            index_edit: -1,
            index_delete: -1
        }
    },
    mounted() {
        this.loadData();
    },
    methods: {
        loadData() {
            axios
                .get('https://bek26.deloydz.io.vn/api/admin/cong-thuc-mon/get-data')
                .then((res) => {
                    this.list_cong_thuc = res.data.data;
                })
        },
        themTinh() {
            this.list_cong_thuc.push({ ...this.create_cong_thuc });
            alert("Thêm mới thành công (tĩnh)!");
            this.create_cong_thuc = { ten_san_pham: '', ten_nguyen_lieu: '', so_luong: 0, don_vi: '' };
        },
        suaTinh() {
            if (this.index_edit !== -1) {
                this.list_cong_thuc[this.index_edit] = { ...this.edit_cong_thuc };
                alert("Cập nhật thành công (tĩnh)!");
                this.index_edit = -1;
            }
        },
        xoaTinh() {
            if (this.index_delete !== -1) {
                this.list_cong_thuc.splice(this.index_delete, 1);
                alert("Xóa thành công (tĩnh)!");
                this.index_delete = -1;
            }
        }
    }
}
</script>
<style></style>