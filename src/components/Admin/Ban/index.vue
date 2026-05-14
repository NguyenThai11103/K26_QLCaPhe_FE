<template>
  <div class="container-fluid py-4">
    <div class="row">
      <!-- FORM THÊM BÀN -->
      <div class="col-lg-4 mb-4">
        
        <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
          <div class="card-header bg-white text-center">
            <h4 class="fw-bold mt-2 mb-2">THÊM BÀN MỚI</h4>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Khu vực bàn</label>
              <select class="form-select">
                <option value="">Chọn khu vực</option>
                <option value="1">Khu vực tầng 1</option>
                <option value="2">Khu vực sân vườn</option>
              </select>
            </div>

            <div class="mb-3">
              <label class="form-label">Tên bàn</label>
              <input type="text" class="form-control" placeholder="Nhập tên bàn (VD: Bàn 01)">
            </div>

            <div class="mb-3">
              <label class="form-label">Tình trạng</label>
              <select class="form-select">
                <option value="1">Đang trống</option>
                <option value="2">Đang sử dụng</option>
                <option value="0">Bảo trì</option>
              </select>
            </div>
            <div class="card-footer text-end">
              <button class="btn btn-primary ">Thêm bàn</button>
            </div>
            
          </div>
        </div>
      </div>

      <!-- TABLE DANH SÁCH BÀN -->
      <div class="col-lg-8">
        <div class="card radius-10 border-top border-0 border-3 border-info shadow-sm">
          <div class="card-header bg-white text-center">
            <h4 class="fw-bold mb-2 mt-2">DANH SÁCH BÀN</h4>
          </div>
          <div class="card-body">
            
            <div class="d-flex mb-3">
              <input type="text" class="form-control me-2" placeholder="Tìm kiếm bàn...">
              <button class="btn btn-success text-nowrap">Tìm kiếm</button>
            </div>
            
            <div class="table-responsive">
              <table class="table table-bordered text-center align-middle">
                <thead>
                  <tr class="bg-primary text-light text-nowrap">
                    <th>#</th>
                    <th>Tên bàn</th>
                    <th>Khu vực</th>
                    <th>Tình trạng</th>
                    <th width="150">Action</th>
                  </tr>
                </thead>
                <tbody>
                  <!-- DỮ LIỆU CỨNG MẪU -->
                  <tr>
                    <td>1</td>
                    <td class="fw-semibold align-middle">Bàn số 01</td>
                    <td class="align-middle">Khu vực tầng 1</td>
                    <td><button class="btn btn-success " style="width: 200px;">Đang trống</button></td>
                    <td>
                      <button class="btn btn-outline-warning btn-sm me-2" data-bs-toggle="modal" data-bs-target="#editTableModal"><i class="fa-solid fa-pen"></i></button>
                      <button class="btn btn-outline-danger btn-sm" data-bs-toggle="modal" data-bs-target="#deleteTableModal"><i class="fa-solid fa-trash"></i></button>
                    </td>
                  </tr>
                  <tr>
                    <td>2</td>
                    <td class="fw-semibold align-middle">Bàn số 02</td>
                    <td class="align-middle"> Khu vực sân vườn</td>
                    <td><button class="btn btn-danger" style="width: 200px;">Đang sử dụng</button></td>
                    <td>
                      <button class="btn btn-outline-warning btn-sm me-2" data-bs-toggle="modal" data-bs-target="#editTableModal"><i class="fa-solid fa-pen"></i></button>
                      <button class="btn btn-outline-danger btn-sm" data-bs-toggle="modal" data-bs-target="#deleteTableModal"><i class="fa-solid fa-trash"></i></button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL SỬA BÀN -->
    <div class="modal fade" id="editTableModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header bg-warning">
            <h5 class="modal-title">Sửa thông tin bàn</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body">
            <div class="mb-3">
              <label class="form-label">Tên bàn</label>
              <input type="text" class="form-control" value="Bàn số 01">
            </div>
            <div class="mb-3">
              <label class="form-label">Khu vực</label>
              <select class="form-select">
                <option selected>Khu vực tầng 1</option>
                <option>Khu vực sân vườn</option>
              </select>
            </div>
          </div>
          <div class="modal-footer">
            <button class="btn btn-secondary" data-bs-dismiss="modal">Hủy</button>
            <button class="btn btn-warning">Lưu thay đổi</button>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL XÓA BÀN -->
    <div class="modal fade" id="deleteTableModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg">
        <div class="modal-content">
          <div class="modal-header bg-danger text-white">
            <h5 class="modal-title">Xác nhận xóa bàn</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body text-center py-3">
            <h5>Bạn có muốn xoá <span class="text-danger fw-bold">"Bàn số 01"</span> không?</h5>
          </div>
          <div class="modal-footer justify-content-center">
            <button class="btn btn-secondary" data-bs-dismiss="modal">Hủy</button>
            <button class="btn btn-danger">Xác nhận xóa</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
    name: "BanIndex" 
}
</script>

<style scoped>
.radius-10 {
  border-radius: 10px;
}
</style>