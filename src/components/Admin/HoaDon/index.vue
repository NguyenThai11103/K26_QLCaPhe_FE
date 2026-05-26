<template>
    <div class="container-fluid">
        <div class="row g-3">

            <div class="col-12">

                <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">

                    <div class="card-header bg-white d-flex justify-content-between align-items-center">

                        <h5 class="mt-2 mb-0">
                            <b>DANH SÁCH HÓA ĐƠN</b>
                        </h5>

                        <button
                            class="btn btn-primary"
                            data-bs-toggle="modal"
                            data-bs-target="#createModal"
                        >
                            Thêm mới
                        </button>

                    </div>

                    <div class="card-body table-responsive">

                        <table class="table table-bordered table-hover mb-0">

                            <thead class="table-primary">

                                <tr class="text-center">
                                    <th>STT</th>
                                    <th>Mã Hóa Đơn</th>
                                    <th>Bàn</th>
                                    <th>Khách Hàng</th>
                                    <th>Tổng Tiền</th>
                                    <th>Tình Trạng</th>
                                    <th>Action</th>
                                </tr>

                            </thead>

                            <tbody>

                                <template
                                    v-for="(value, index) in list_hoa_don"
                                    :key="index"
                                >

                                    <tr class="text-center">

                                        <th class="align-middle text-center">
                                            {{ index + 1 }}
                                        </th>

                                        <td class="align-middle">
                                            {{ value.ma_hoa_don }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ten_ban }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.ho_va_ten }}
                                        </td>

                                        <td class="align-middle">
                                            {{ value.tong_tien }}
                                        </td>

                                        <td class="align-middle">

                                            <button
                                                v-if="value.tinh_trang == 1"
                                                class="btn btn-warning w-100 btn-sm"
                                            >
                                                Chờ thanh toán
                                            </button>

                                            <button
                                                v-else
                                                class="btn btn-success w-100 btn-sm"
                                            >
                                                Đã thanh toán
                                            </button>

                                        </td>

                                        <td class="align-middle d-flex justify-content-center gap-2">

                                            <button
                                                @click="edit_hoa_don = Object.assign({}, value); index_edit = index"
                                                class="btn btn-primary btn-sm"
                                                data-bs-toggle="modal"
                                                data-bs-target="#updateModal"
                                            >
                                                Cập nhật
                                            </button>

                                            <button
                                                @click="index_delete = index"
                                                class="btn btn-danger btn-sm"
                                                data-bs-toggle="modal"
                                                data-bs-target="#deleteModal"
                                            >
                                                Xóa
                                            </button>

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

    <!-- CREATE -->
    <div
        class="modal fade"
        id="createModal"
        tabindex="-1"
    >
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-primary">

                    <h1 class="modal-title text-white fs-5">
                        Thêm mới hóa đơn
                    </h1>

                    <button
                        type="button"
                        class="btn-close"
                        data-bs-dismiss="modal"
                    ></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Mã Hóa Đơn</label>

                        <input
                            v-model="create_hoa_don.ma_hoa_don"
                            type="text"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>ID Bàn</label>

                        <input
                            v-model="create_hoa_don.id_ban"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>ID Khách Hàng</label>

                        <input
                            v-model="create_hoa_don.id_khach_hang"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>Tổng Tiền</label>

                        <input
                            v-model="create_hoa_don.tong_tien"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select
                            v-model="create_hoa_don.tinh_trang"
                            class="form-control mt-2"
                        >
                            <option value="1">Chờ thanh toán</option>
                            <option value="0">Đã thanh toán</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button
                        type="button"
                        class="btn btn-secondary"
                        data-bs-dismiss="modal"
                    >
                        Đóng
                    </button>

                    <button
                        @click="themHoaDonTinh()"
                        type="button"
                        class="btn btn-primary"
                        data-bs-dismiss="modal"
                    >
                        Xác nhận thêm
                    </button>

                </div>

            </div>

        </div>
    </div>

    <!-- UPDATE -->
    <div
        class="modal fade"
        id="updateModal"
        tabindex="-1"
    >
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-primary">

                    <h1 class="modal-title text-white fs-5">
                        Cập nhật hóa đơn
                    </h1>

                    <button
                        type="button"
                        class="btn-close"
                        data-bs-dismiss="modal"
                    ></button>

                </div>

                <div class="modal-body">

                    <div class="mb-2">
                        <label>Mã Hóa Đơn</label>

                        <input
                            v-model="edit_hoa_don.ma_hoa_don"
                            type="text"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>ID Bàn</label>

                        <input
                            v-model="edit_hoa_don.id_ban"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>ID Khách Hàng</label>

                        <input
                            v-model="edit_hoa_don.id_khach_hang"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>Tổng Tiền</label>

                        <input
                            v-model="edit_hoa_don.tong_tien"
                            type="number"
                            class="form-control mt-2"
                        >
                    </div>

                    <div class="mb-2">
                        <label>Tình Trạng</label>

                        <select
                            v-model="edit_hoa_don.tinh_trang"
                            class="form-control mt-2"
                        >
                            <option value="1">Chờ thanh toán</option>
                            <option value="0">Đã thanh toán</option>
                        </select>
                    </div>

                </div>

                <div class="modal-footer">

                    <button
                        type="button"
                        class="btn btn-secondary"
                        data-bs-dismiss="modal"
                    >
                        Đóng
                    </button>

                    <button
                        @click="capNhatHoaDonTinh()"
                        type="button"
                        class="btn btn-primary"
                        data-bs-dismiss="modal"
                    >
                        Lưu thay đổi
                    </button>

                </div>

            </div>

        </div>
    </div>

    <!-- DELETE -->
    <div
        class="modal fade"
        id="deleteModal"
        tabindex="-1"
    >
        <div class="modal-dialog">

            <div class="modal-content">

                <div class="modal-header bg-danger">

                    <h1 class="modal-title text-white fs-5">
                        Xóa hóa đơn
                    </h1>

                    <button
                        type="button"
                        class="btn-close"
                        data-bs-dismiss="modal"
                    ></button>

                </div>

                <div class="modal-body">

                    <div
                        class="alert alert-danger"
                        role="alert"
                    >
                        Bạn có chắc chắn muốn xóa hóa đơn này không?
                    </div>

                </div>

                <div class="modal-footer">

                    <button
                        type="button"
                        class="btn btn-secondary"
                        data-bs-dismiss="modal"
                    >
                        Đóng
                    </button>

                    <button
                        @click="xoaHoaDonTinh()"
                        type="button"
                        class="btn btn-danger"
                        data-bs-dismiss="modal"
                    >
                        Xác nhận xóa
                    </button>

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

            list_hoa_don: [],

            create_hoa_don: {
                ma_hoa_don: '',
                id_ban: '',
                id_khach_hang: '',
                tong_tien: 0,
                tinh_trang: 1
            },

            edit_hoa_don: {},

            index_edit: -1,

            index_delete: -1
        }
    },

    mounted() {
        this.loadDataHoaDon();
    },

    methods: {

        loadDataHoaDon() {

            axios
                .get('https://bek26.deloydz.io.vn/api/admin/hoa-don/get-data')
                .then((res) => {

                    this.list_hoa_don = res.data.data || [];

                });

        },

        themHoaDonTinh() {

            const data = {

                ...this.create_hoa_don,

                ten_ban: 'Bàn ' + (this.create_hoa_don.id_ban || ''),

                ho_va_ten: 'Khách ' + (this.create_hoa_don.id_khach_hang || '')
            };

            this.list_hoa_don.push(data);

            alert("Đã thêm hóa đơn mới!");

            this.create_hoa_don = {
                ma_hoa_don: '',
                id_ban: '',
                id_khach_hang: '',
                tong_tien: 0,
                tinh_trang: 1
            };

        },

        capNhatHoaDonTinh() {

            if (this.index_edit !== -1) {

                this.list_hoa_don[this.index_edit] = {

                    ...this.edit_hoa_don,

                    ten_ban: 'Bàn ' + (this.edit_hoa_don.id_ban || ''),

                    ho_va_ten: 'Khách ' + (this.edit_hoa_don.id_khach_hang || '')
                };

                alert("Đã cập nhật thành công!");

                this.index_edit = -1;
            }

        },

        xoaHoaDonTinh() {

            if (this.index_delete !== -1) {

                this.list_hoa_don.splice(this.index_delete, 1);

                alert("Đã xóa hóa đơn thành công!");

                this.index_delete = -1;
            }

        }

    }

}
</script>

<style></style>