<template>
	<div class="nav-container primary-menu">
		<div class="mobile-topbar-header">
			<div>
				<img src="../../assets/images/logo-icon.png" class="logo-icon" alt="logo icon">
			</div>
			<div>
				<h4 class="logo-text">Rukada</h4>
			</div>
			<div class="toggle-icon ms-auto"><i class='bx bx-arrow-to-left'></i>
			</div>
		</div>
		<nav class="navbar navbar-expand-xl w-100">
			<ul class="navbar-nav justify-content-start flex-grow-1 gap-1">
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class='bx bx-home-circle'></i>
						</div>
						<div class="menu-title">Dashboard</div>
					</a>
					<ul class="dropdown-menu">
						<li> <a class="dropdown-item" href="index.html"><i class="bx bx-right-arrow-alt"></i>Default</a>
						</li>
						<li> <a class="dropdown-item" href="index2.html"><i
									class="bx bx-right-arrow-alt"></i>Alternate</a>
						</li>
						<li> <a class="dropdown-item" href="index3.html"><i
									class="bx bx-right-arrow-alt"></i>Graphical</a>
						</li>
					</ul>
				</li>
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class="fa-solid fa-circle-user"></i>
						</div>
						<div class="menu-title">Quản lý người dùng</div>
					</a>
					<ul class="dropdown-menu">
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/nhan-vien">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Nhân Viên</div>
							</router-link>
						</li>

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/khach-hang">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Khách Hàng</div>
							</router-link>
						</li>
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/nha-cung-cap">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Nhà Cung Cấp</div>
							</router-link>
						</li>
					</ul>
				</li>
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class='bx bx-home-circle'></i>
						</div>
						<div class="menu-title">Quản lý bàn</div>
					</a>
					<ul class="dropdown-menu">
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/ban">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Bàn</div>
							</router-link>
						</li>

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/khu-vuc-ban">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Khu Vực Bàn</div>
							</router-link>
						</li>
					</ul>
				</li>
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class="fa-brands fa-product-hunt"></i>
						</div>
						<div class="menu-title">Quản lý sản phẩm</div>
					</a>
					<ul class="dropdown-menu">
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/san-pham">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Sản Phẩm</div>
							</router-link>
						</li>

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/cong-thuc-mon">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Công Thức Món</div>
							</router-link>
						</li>
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/danh-muc">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Danh Mục</div>
							</router-link>
						</li>
						<li class="nav-item">
							<router-link class="nav-link" to="/admin/nguyen-lieu">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Nguyên Liệu</div>
							</router-link>
						</li>
					</ul>
				</li>
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class="fa-solid fa-table"></i>
						</div>
						<div class="menu-title">Quản lý ca làm</div>
					</a>
					<ul class="dropdown-menu">

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/ca-lam-viec">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Ca Làm Việc</div>
							</router-link>
						</li>

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/phan-cong-ca-lam">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Phân Công Ca Làm</div>
							</router-link>
						</li>
					</ul>
				</li>
				<li class="nav-item dropdown">
					<a href="javascript:;" class="nav-link dropdown-toggle dropdown-toggle-nocaret"
						data-bs-toggle="dropdown">
						<div class="parent-icon"><i class='bx bx-home-circle'></i>
						</div>
						<div class="menu-title">Quản lý chức vụ</div>
					</a>
					<ul class="dropdown-menu">

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/chuc-vu">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Chức Vụ</div>
							</router-link>
						</li>

						<li class="nav-item">
							<router-link class="nav-link" to="/admin/chuc-nang">
								<div class="parent-icon"><i class="fa-solid fa-arrow-right"></i></div>
								<div class="menu-title text-nowrap">Chức Năng</div>
							</router-link>
						</li>
					</ul>
				</li>
				<li class="nav-item">
					<router-link class="nav-link" to="/admin/hoa-don">
						<div class="parent-icon"><i class="fa-solid fa-file-invoice"></i></div>
						<div class="menu-title text-nowrap">Hóa Đơn</div>
					</router-link>
				</li>
				<li class="nav-item">
					<router-link class="nav-link" to="/admin/voucher">
						<div class="parent-icon"><i class="fa-solid fa-ticket"></i></div>
						<div class="menu-title text-nowrap">Voucher</div>
					</router-link>
				</li>
				<li class="nav-item">
					<router-link class="nav-link" to="/admin/phieu-nhap-kho">
						<div class="parent-icon"><i class="fa-solid fa-box-archive"></i></div>
						<div class="menu-title text-nowrap">Phiếu Nhập Kho</div>
					</router-link>
				</li>
			</ul>
		</nav>
	</div>
</template>
<script>
export default {

}
</script>
<style></style>