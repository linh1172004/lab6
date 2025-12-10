<template>
  <div class="card shadow-sm mt-4">
    <div class="card-header bg-primary text-white">
      <h3 class="mb-0 h5">Bài 4: Quản lý học sinh</h3>
    </div>
    <div class="card-body">
      <div class="row">
        <div class="col-md-4 mb-3">
          <div class="p-3 border rounded bg-light">
            <h5 class="text-primary mb-3">{{ isEdit ? 'Cập nhật thông tin' : 'Thêm học sinh' }}</h5>
            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label class="form-label fw-bold">Họ tên:</label>
                <input v-model="student.name" class="form-control" placeholder="Nhập họ tên" required />
              </div>
              <div class="mb-3">
                <label class="form-label fw-bold">Điểm:</label>
                <input 
                    v-model="student.score" 
                    type="number" 
                    min="0" max="10" 
                    step="0.1" 
                    class="form-control" 
                    placeholder="Nhập điểm" 
                    required 
                    @input="validateStudentScore"
                />
              </div>
              <div class="mb-3">
                <label class="form-label fw-bold">Ngày sinh:</label>
                <input v-model="student.dob" type="date" class="form-control" required />
              </div>
              <div class="d-grid gap-2">
                <button type="submit" class="btn" :class="isEdit ? 'btn-warning' : 'btn-success'">
                  {{ isEdit ? 'Cập nhật' : 'Thêm mới' }}
                </button>
                <button v-if="isEdit" type="button" class="btn btn-secondary" @click="cancelEdit">Hủy</button>
              </div>
            </form>
          </div>
        </div>

        <div class="col-md-8">
          <h5 class="text-primary">Danh sách học sinh</h5>
          <div class="table-responsive">
            <table class="table table-hover table-bordered align-middle">
              <thead class="table-light">
                <tr>
                  <th>Họ và tên</th>
                  <th class="text-center">Điểm</th>
                  <th class="text-center">Ngày sinh</th>
                  <th class="text-center">Hành động</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(stu, idx) in list" :key="idx">
                  <td>{{ stu.name }}</td>
                  <td class="text-center fw-bold" :class="stu.score < 5 ? 'text-danger' : 'text-success'">
                    {{ stu.score }}
                  </td>
                  <td class="text-center">{{ stu.dob }}</td>
                  <td class="text-center">
                    <button class="btn btn-sm btn-warning me-2" @click="editStu(idx)">
                      <i class="bi bi-pencil-square"></i> Sửa
                    </button>
                    <button class="btn btn-sm btn-danger" @click="delStu(idx)">
                      <i class="bi bi-trash"></i> Xóa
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
</template>

<script setup>
import { ref, reactive, onMounted, watch } from 'vue';

// Khởi tạo danh sách rỗng (sẽ load từ session)
const list = ref([]);

const student = reactive({ name: '', score: '', dob: '' });
const isEdit = ref(false);
let editIndex = -1;

// Load dữ liệu khi trang tải
onMounted(() => {
    const savedList = sessionStorage.getItem('studentList');
    if (savedList) {
        list.value = JSON.parse(savedList);
    } else {
        // Dữ liệu mẫu ban đầu nếu chưa có session
        list.value = [
            { name: 'Nguyễn Chí Hùng', score: 8, dob: '2006-01-01' },
            { name: 'Phạm Thị Lan', score: 9, dob: '2006-05-15' }
        ];
    }
});

// Hàm lưu vào Session Storage
const saveToSession = () => {
    sessionStorage.setItem('studentList', JSON.stringify(list.value));
};

// Hàm validate điểm cho form bài 4
const validateStudentScore = () => {
    if (student.score > 10) student.score = 10;
    if (student.score < 0) student.score = 0;
};

function submitForm() {
  if (isEdit.value) {
    list.value[editIndex] = { ...student };
    cancelEdit();
  } else {
    list.value.push({ ...student });
    // Reset form
    student.name = ''; student.score = ''; student.dob = '';
  }
  saveToSession(); // Lưu ngay sau khi thêm/sửa
}

function editStu(index) {
  Object.assign(student, list.value[index]);
  isEdit.value = true;
  editIndex = index;
}

function delStu(index) {
  if(confirm('Bạn có chắc muốn xóa học sinh này?')) {
    list.value.splice(index, 1);
    saveToSession(); // Lưu ngay sau khi xóa
  }
}

function cancelEdit() {
  isEdit.value = false;
  editIndex = -1;
  student.name = ''; student.score = ''; student.dob = '';
}
</script>