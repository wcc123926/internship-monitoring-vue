<script setup>
// Import Vue
import { ref, onMounted, computed, watch } from 'vue';
import { useRouter } from 'vue-router';
import { useMediaQuery } from '@vueuse/core';

// Import Lucide
import {
  Minimize,
  Maximize,
  Eye,
  Clock,
  FileText,
  AlertCircle,
  User,
  Calendar,
  Building2,
  Mail,
  Phone,
  MapPin,
  ChevronRight,
  CheckCircle2,
  XCircle,
  AlertTriangle,
  ArrowRight,
  ExternalLink,
} from 'lucide-vue-next';

// Import API
import { api, LARAVEL_BASE_URL, getToken } from '@/api';

// Import UI components
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';
import { Badge } from '@/components/ui/badge';
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from '@/components/ui/card';
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table';
import {
  Pagination,
  PaginationEllipsis,
  PaginationFirst,
  PaginationLast,
  PaginationItem,
  PaginationNext,
  PaginationPrevious,
} from '@/components/ui/pagination';
import {
  Drawer,
  DrawerContent,
  DrawerHeader,
  DrawerTitle,
  DrawerDescription,
  DrawerFooter,
  DrawerClose,
} from '@/components/ui/drawer';
import {
  Tabs,
  TabsList,
  TabsTrigger,
  TabsContent,
} from '@/components/ui/tabs';

// State
const router = useRouter();
const internshipList = ref([]);
const studentList = ref([]);
const isLoading = ref(false);

const isDesktop = useMediaQuery('(min-width: 768px)');

// Search
const internshipSearchQuery = ref('');
const studentSearchQuery = ref('');

// Pagination
const internshipCurrentPage = ref(1);
const studentCurrentPage = ref(1);
const itemsPerPage = ref(5);

// Toggle maximize
const internshipMaximized = ref(true);
const studentMaximized = ref(false);

// Drawer State
const drawerOpen = ref(false);
const selectedStudent = ref(null);
const selectedInternship = ref(null);
const activeDrawerTab = ref('overview');

// Open drawer for internship
const openInternshipDetail = (internship) => {
  selectedInternship.value = internship;
  selectedStudent.value = internship.student;
  activeDrawerTab.value = 'overview';
  drawerOpen.value = true;
};

// Open drawer for student
const openStudentDetail = (student) => {
  selectedStudent.value = student;
  selectedInternship.value = internshipList.value.find(
    (i) => i.student_id === student.id
  );
  activeDrawerTab.value = 'overview';
  drawerOpen.value = true;
};

// Close drawer
const closeDrawer = () => {
  drawerOpen.value = false;
  setTimeout(() => {
    selectedStudent.value = null;
    selectedInternship.value = null;
  }, 300);
};

// Calculate progress percentage
const progressPercentage = computed(() => {
  if (!selectedInternship.value?.start_date || !selectedInternship.value?.end_date) {
    return 0;
  }

  const currentDate = new Date();
  const startDate = new Date(selectedInternship.value.start_date);
  const endDate = new Date(selectedInternship.value.end_date);

  if (isNaN(startDate.getTime()) || isNaN(endDate.getTime())) {
    return 0;
  }

  const elapsedTime = currentDate.getTime() - startDate.getTime();
  const totalDuration = endDate.getTime() - startDate.getTime();

  if (elapsedTime <= 0) return 0;
  if (elapsedTime >= totalDuration) return 100;

  return Math.floor((elapsedTime / totalDuration) * 100);
});

// Get status badge
const getStatusBadge = (status) => {
  if (status === true || status === 'active') {
    return { variant: 'default', class: 'bg-emerald-100 text-emerald-800 border-emerald-200', text: 'Active' };
  }
  return { variant: 'secondary', class: 'bg-gray-100 text-gray-800 border-gray-200', text: 'Inactive' };
};

// Calculate date offset from start date
const getDateAfterStart = (daysAfter) => {
  if (!selectedInternship.value?.start_date) return null;
  const startDate = new Date(selectedInternship.value.start_date);
  const resultDate = new Date(startDate);
  resultDate.setDate(startDate.getDate() + daysAfter);
  return resultDate.toISOString().split('T')[0];
};

// Get current internship phase
const getInternshipPhase = computed(() => {
  if (!selectedInternship.value) return { phase: 'not_started', label: '未开始', progress: 0 };
  
  const progress = progressPercentage.value;
  
  if (progress === 0) {
    // 还没到开始日期，或缺少必要信息
    if (!selectedInternship.value.teacher) {
      return { phase: 'waiting_teacher', label: '等待分配指导老师', progress: 0, blocked: true };
    }
    if (!selectedInternship.value.file) {
      return { phase: 'waiting_docs', label: '等待提交实习协议', progress: 0, blocked: true };
    }
    return { phase: 'pending', label: '待开始', progress: 0 };
  }
  
  if (progress < 30) return { phase: 'early', label: '实习初期', progress: progress };
  if (progress < 60) return { phase: 'mid', label: '实习中期', progress: progress };
  if (progress < 90) return { phase: 'late', label: '实习后期', progress: progress };
  if (progress < 100) return { phase: 'final', label: '实习收尾', progress: progress };
  return { phase: 'completed', label: '实习完成', progress: 100 };
});

// Timeline events - 更真实的时间线逻辑
const timelineEvents = computed(() => {
  const events = [];
  
  if (!selectedInternship.value) return events;

  const internship = selectedInternship.value;
  const phase = getInternshipPhase.value;

  // 1. 实习开始（基于真实 start_date）
  if (internship.start_date) {
    events.push({
      id: 1,
      title: '实习开始',
      date: internship.start_date,
      description: '实习正式开始',
      status: 'completed',
      type: 'milestone',
    });
  }

  // 2. 指导老师分配
  if (internship.teacher) {
    events.push({
      id: 2,
      title: '指导老师已分配',
      date: getDateAfterStart(3) || '待确认',
      description: `指导老师：${internship.teacher?.user?.name || '待确认'}`,
      status: 'completed',
      type: 'assignment',
    });
  } else {
    // 老师未分配 - 显示为卡点
    events.push({
      id: 2,
      title: '等待分配指导老师',
      date: '待分配',
      description: '需要为该学生分配指导老师',
      status: 'blocked',
      type: 'blocked',
    });
  }

  // 3. 实习协议/材料提交
  if (internship.file) {
    events.push({
      id: 3,
      title: '实习材料已提交',
      date: getDateAfterStart(7) || '待确认',
      description: '实习协议/cover letter 已提交',
      status: 'completed',
      type: 'document',
    });
  } else if (internship.teacher) {
    // 老师已分配但材料未提交
    events.push({
      id: 3,
      title: '等待提交实习材料',
      date: '待提交',
      description: '学生尚未提交实习协议',
      status: 'blocked',
      type: 'blocked',
    });
  }

  // 4. 基于进度的里程碑
  if (phase.progress >= 30) {
    events.push({
      id: 4,
      title: '初期报告提交',
      date: getDateAfterStart(30) || '进行中',
      description: '第一月实习报告已提交',
      status: 'completed',
      type: 'report',
    });
  } else if (phase.progress > 0 && internship.teacher && internship.file) {
    events.push({
      id: 4,
      title: '初期报告待提交',
      date: getDateAfterStart(30) || '预计日期',
      description: '预计需要提交第一月实习报告',
      status: 'upcoming',
      type: 'report',
    });
  }

  if (phase.progress >= 60) {
    events.push({
      id: 5,
      title: '中期报告提交',
      date: getDateAfterStart(60) || '进行中',
      description: '中期实习报告已提交',
      status: 'completed',
      type: 'report',
    });
  } else if (phase.progress >= 30) {
    events.push({
      id: 5,
      title: '中期报告待提交',
      date: getDateAfterStart(60) || '预计日期',
      description: '预计需要提交中期实习报告',
      status: 'upcoming',
      type: 'report',
    });
  }

  // 5. 进行中状态
  if (phase.progress > 0 && phase.progress < 100 && !phase.blocked) {
    events.push({
      id: 6,
      title: '实习进行中',
      date: '当前',
      description: `当前进度：${phase.progress}% - ${phase.label}`,
      status: 'in_progress',
      type: 'ongoing',
    });
  }

  // 6. 预计完成
  if (internship.end_date) {
    events.push({
      id: 7,
      title: '实习预计完成',
      date: internship.end_date,
      description: '实习结束日期',
      status: phase.progress >= 100 ? 'completed' : 'upcoming',
      type: 'milestone',
    });
  }

  return events;
});

// Pending actions - 明确显示学生卡点和老师下一步
const pendingActions = computed(() => {
  const actions = [];
  
  if (!selectedInternship.value) {
    // 没有实习记录
    if (selectedStudent.value) {
      actions.push({
        id: 1,
        title: '该学生暂无实习记录',
        description: '需要确认学生是否已提交实习申请或分配实习单位。',
        priority: 'high',
        type: 'info',
        blockedAt: '实习分配阶段',
      });
    }
    return actions;
  }

  const internship = selectedInternship.value;
  const phase = getInternshipPhase.value;

  // ========== 卡点检测 - 按优先级排序 ==========

  // 1. 最高优先级：缺少指导老师
  if (!internship.teacher) {
    actions.push({
      id: 1,
      title: '⚠️ 缺少指导老师',
      description: '该学生尚未分配指导老师。请尽快分配老师以便开始指导。',
      priority: 'high',
      type: 'blocked',
      blockedAt: '指导老师分配',
      action: '分配指导老师',
    });
  }

  // 2. 缺少实习材料
  if (!internship.file) {
    if (internship.teacher) {
      actions.push({
        id: 2,
        title: '⏳ 等待学生提交材料',
        description: '指导老师已分配，但学生尚未提交实习协议/cover letter。请提醒学生提交。',
        priority: 'high',
        type: 'waiting',
        blockedAt: '材料提交',
        action: '催促学生提交',
      });
    } else {
      actions.push({
        id: 2,
        title: '📋 缺少实习材料',
        description: '学生尚未提交实习协议/cover letter。请确认学生是否已提交申请。',
        priority: 'medium',
        type: 'info',
        blockedAt: '材料提交',
        action: '确认材料状态',
      });
    }
  }

  // 3. 基于进度阶段的待办
  if (internship.teacher && internship.file) {
    // 中期评估
    if (phase.progress >= 40 && phase.progress < 60) {
      actions.push({
        id: 3,
        title: '📊 中期评估即将到期',
        description: `学生当前进度 ${phase.progress}%，已进入${phase.label}阶段。建议安排中期评估会议。`,
        priority: 'medium',
        type: 'evaluation',
        blockedAt: null,
        action: '安排中期评估',
      });
    }

    // 后期跟进
    if (phase.progress >= 60 && phase.progress < 80) {
      actions.push({
        id: 4,
        title: '📈 实习进度跟进',
        description: `学生当前进度 ${phase.progress}%，处于${phase.label}阶段。请定期跟进学生实习情况。`,
        priority: 'low',
        type: 'followup',
        blockedAt: null,
        action: '定期跟进',
      });
    }

    // 收尾阶段
    if (phase.progress >= 80 && phase.progress < 100) {
      actions.push({
        id: 5,
        title: '🎯 实习收尾准备',
        description: `学生当前进度 ${phase.progress}%，处于${phase.label}阶段。请提醒学生准备最终报告和总结。`,
        priority: 'high',
        type: 'final',
        blockedAt: null,
        action: '准备最终评审',
      });
    }

    // 完成确认
    if (phase.progress >= 100) {
      actions.push({
        id: 6,
        title: '✅ 实习完成确认',
        description: '学生实习进度已达100%。请确认最终报告已提交并完成最终评估。',
        priority: 'medium',
        type: 'complete',
        blockedAt: null,
        action: '完成最终确认',
      });
    }
  }

  return actions;
});

// Submitted materials - 只显示真实数据
const submittedMaterials = computed(() => {
  const materials = [];

  if (selectedInternship.value?.file) {
    materials.push({
      id: 1,
      title: '实习协议 / Cover Letter',
      type: 'PDF Document',
      status: 'submitted',
      submittedAt: '已提交',
      fileUrl: getFullFileUrl(selectedInternship.value.file),
      isRealData: true,
    });
  }

  return materials;
});

// Get priority badge
const getPriorityBadge = (priority) => {
  switch (priority) {
    case 'high':
      return { variant: 'destructive', class: 'bg-red-100 text-red-800 border-red-200' };
    case 'medium':
      return { variant: 'default', class: 'bg-amber-100 text-amber-800 border-amber-200' };
    case 'low':
      return { variant: 'secondary', class: 'bg-blue-100 text-blue-800 border-blue-200' };
    default:
      return { variant: 'secondary', class: '' };
  }
};

// Toggle maximize functions
const toggleInternshipMaximize = () => {
  internshipMaximized.value = !internshipMaximized.value;
  if (internshipMaximized.value) {
    studentMaximized.value = false;
  }
};

const toggleStudentMaximize = () => {
  studentMaximized.value = !studentMaximized.value;
  if (studentMaximized.value) {
    internshipMaximized.value = false;
  }
};

// Computed properties
const filteredInternships = computed(() => {
  if (!internshipSearchQuery.value) {
    return internshipList.value;
  }

  const query = internshipSearchQuery.value.toLowerCase();
  return internshipList.value.filter(
    (internship) =>
      internship.student.user.name.toLowerCase().includes(query) ||
      internship.industry.name.toLowerCase().includes(query)
  );
});

const filteredStudents = computed(() => {
  if (!studentSearchQuery.value) {
    return studentList.value;
  }

  const query = studentSearchQuery.value.toLowerCase();
  return studentList.value.filter((student) =>
    student.user.name.toLowerCase().includes(query)
  );
});

const totalPagesInternship = computed(() =>
  Math.max(1, Math.ceil(filteredInternships.value.length / itemsPerPage.value))
);

const totalPagesStudent = computed(() =>
  Math.max(1, Math.ceil(filteredStudents.value.length / itemsPerPage.value))
);

const paginatedInternships = computed(() => {
  const start = (internshipCurrentPage.value - 1) * itemsPerPage.value;
  const end = start + itemsPerPage.value;
  return filteredInternships.value.slice(start, end);
});

const paginatedStudents = computed(() => {
  const start = (studentCurrentPage.value - 1) * itemsPerPage.value;
  const end = start + itemsPerPage.value;
  return filteredStudents.value.slice(start, end);
});

// Internship pagination
const canPreviousPageInternship = computed(
  () => internshipCurrentPage.value > 1
);
const canNextPageInternship = computed(
  () => internshipCurrentPage.value < totalPagesInternship.value
);

const goToPageInternship = (page) => {
  internshipCurrentPage.value = page;
};

const previousPageInternship = () => {
  if (canPreviousPageInternship.value) internshipCurrentPage.value--;
};

const nextPageInternship = () => {
  if (canNextPageInternship.value) internshipCurrentPage.value++;
};

// Student pagination
const canPreviousPageStudent = computed(() => studentCurrentPage.value > 1);
const canNextPageStudent = computed(
  () => studentCurrentPage.value < totalPagesStudent.value
);

const goToPageStudent = (page) => {
  studentCurrentPage.value = page;
};

const previousPageStudent = () => {
  if (canPreviousPageStudent.value) studentCurrentPage.value--;
};

const nextPageStudent = () => {
  if (canNextPageStudent.value) studentCurrentPage.value++;
};

// Fetch data
const fetchInternships = async () => {
  isLoading.value = true;
  try {
    const token = getToken();
    const headers = { Authorization: `Bearer ${token}` };

    const response = await api.get('/internships', { headers });
    internshipList.value = response.data.all_data;
    console.log('Fetched internships:', internshipList.value);
  } catch (error) {
    console.error(error);
    toast.error('Failed to fetch internships');
  } finally {
    isLoading.value = false;
  }
};

const fetchStudents = async () => {
  isLoading.value = true;
  try {
    const token = getToken();
    const headers = { Authorization: `Bearer ${token}` };

    const response = await api.get('/students', { headers });
    studentList.value = response.data.all_data;
    console.log('Fetched students:', studentList.value);
  } catch (error) {
    console.error(error);
    toast.error('Failed to fetch students');
  } finally {
    isLoading.value = false;
  }
};

const getFullFileUrl = (filePath) => {
  if (!filePath) return '#';

  if (filePath.startsWith('http')) {
    return filePath;
  }

  return `${LARAVEL_BASE_URL}/storage/${filePath}`;
};

onMounted(() => {
  fetchInternships();
  fetchStudents();
});

watch(internshipSearchQuery, () => {
  internshipCurrentPage.value = 1;
});

watch(studentSearchQuery, () => {
  studentCurrentPage.value = 1;
});
</script>

<template>
  <RoleGuard :allowed-roles="['teacher']">
    <div
      class="container mx-auto py-6 max-w-4xl grid grid-cols-1 md:grid-cols-8 gap-4"
    >
      <!-- Internship List -->
      <Card
        class="min-h-screen"
        :class="{
          'col-span-1 md:col-span-5': internshipMaximized,
          'col-span-1 md:col-span-3': studentMaximized,
        }"
      >
        <CardHeader class="flex justify-between items-center">
          <div class="flex flex-col">
            <CardTitle class="text-xl capitalize"
              >Internship Progress</CardTitle
            >
            <CardDescription>Current status and completion</CardDescription>
          </div>
          <div v-if="isDesktop">
            <Button
              v-if="!internshipMaximized"
              @click="toggleInternshipMaximize"
              variant="outline"
              ><Maximize
            /></Button>
            <Button v-else variant="outline" disabled><Minimize /></Button>
          </div>
        </CardHeader>
        <CardContent class="flex-1 flex flex-col justify-start">
          <Input
            v-model="internshipSearchQuery"
            class="max-w-sm my-2"
            placeholder="Search..."
          />
          <Table>
            <TableHeader>
              <TableRow>
                <TableHead>Student Name</TableHead>
                <TableHead>Industry Name</TableHead>
                <TableHead>Teacher Name</TableHead>
                <TableHead>File</TableHead>
                <TableHead class="text-right">Start Date - End Date</TableHead>
              </TableRow>
            </TableHeader>
            <TableBody>
              <TableRow v-if="isLoading">
                <TableCell colspan="5" class="text-center py-4">
                  Loading internships...
                </TableCell>
              </TableRow>

              <template v-else-if="paginatedInternships.length > 0">
                <TableRow
                  v-for="internship in paginatedInternships"
                  :key="internship.id"
                  @click="openInternshipDetail(internship)"
                  class="cursor-pointer hover:bg-gray-50 transition-colors"
                >
                  <TableCell class="font-medium">
                    <div class="flex items-center gap-2">
                      <span>{{ internship.student?.user?.name || 'Unknown' }}</span>
                      <Eye class="w-4 h-4 text-gray-400 opacity-0 group-hover:opacity-100" />
                    </div>
                  </TableCell>
                  <TableCell>
                    {{ internship.industry?.name || 'Unknown' }}
                  </TableCell>
                  <TableCell>{{
                    internship.teacher?.user?.name || 'Unknown'
                  }}</TableCell>
                  <TableCell>
                    <a
                      :href="getFullFileUrl(internship.file)"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-blue-500 hover:underline"
                      @click.stop
                      >View</a
                    >
                  </TableCell>
                  <TableCell class="text-right"
                    >{{ internship.start_date || 'Unknown' }} -
                    {{ internship.end_date || 'Unknown' }}</TableCell
                  >
                </TableRow>
              </template>

              <TableRow v-else>
                <TableCell colspan="5" class="text-center py-4">
                  No Data Found, Please try login again
                </TableCell>
              </TableRow>
            </TableBody>
          </Table>
        </CardContent>
        <CardFooter class="flex flex-col items-center gap-4">
          <div class="text-sm text-gray-500">
            Showing
            <span class="font-medium">{{ paginatedInternships.length }}</span>
            of
            <span class="font-medium">{{ filteredInternships.length }}</span>
            internships
          </div>

          <!-- Pagination Controls -->
          <Pagination class="gap-2 sm:gap-4 md:gap-8">
            <!-- Mobile -->
            <div class="flex md:hidden gap-2">
              <PaginationItem>
                <PaginationPrevious
                  @click="previousPageInternship"
                  :disabled="!canPreviousPageInternship"
                />
              </PaginationItem>

              <div class="flex items-center mx-2">
                <span class="text-sm"
                  >{{ internshipCurrentPage }} /
                  {{ totalPagesInternship }}</span
                >
              </div>

              <PaginationItem>
                <PaginationNext
                  @click="nextPageInternship"
                  :disabled="!canNextPageInternship"
                />
              </PaginationItem>
            </div>

            <!-- Desktop -->
            <div
              class="hidden md:grid md:grid-cols-4 md:gap-4 md:items-center md:w-full"
            >
              <div class="flex gap-12 justify-end">
                <PaginationItem v-if="totalPagesInternship > 2">
                  <PaginationFirst
                    @click="goToPageInternship(1)"
                    :disabled="internshipCurrentPage === 1"
                  />
                </PaginationItem>
                <PaginationItem>
                  <PaginationPrevious
                    @click="previousPageInternship"
                    :disabled="!canPreviousPageInternship"
                  />
                </PaginationItem>
              </div>

              <!-- Page Numbers -->
              <div class="col-span-2 flex justify-center space-x-2">
                <template v-for="page in totalPagesInternship" :key="page">
                  <!-- Show first page, last page, and pages around current page -->
                  <PaginationItem
                    v-if="
                      page === 1 ||
                      page === totalPagesInternship ||
                      (page >= internshipCurrentPage - 1 &&
                        page <= internshipCurrentPage + 1)
                    "
                  >
                    <Button
                      variant="outline"
                      :class="{
                        'bg-blue-100': internshipCurrentPage === page,
                      }"
                      @click="goToPageInternship(page)"
                    >
                      {{ page }}
                    </Button>
                  </PaginationItem>

                  <!-- Show ellipsis where needed -->
                  <PaginationItem
                    v-else-if="
                      (page === 2 && internshipCurrentPage > 3) ||
                      (page === totalPagesInternship - 1 &&
                        internshipCurrentPage < totalPagesInternship - 2)
                    "
                  >
                    <PaginationEllipsis />
                  </PaginationItem>
                </template>
              </div>

              <div class="flex gap-12 justify-start">
                <PaginationItem>
                  <PaginationNext
                    @click="nextPageInternship"
                    :disabled="!canNextPageInternship"
                  />
                </PaginationItem>
                <PaginationItem v-if="totalPagesInternship > 2">
                  <PaginationLast
                    @click="goToPageInternship(totalPagesInternship)"
                    :disabled="internshipCurrentPage === totalPagesInternship"
                  />
                </PaginationItem>
              </div>
            </div>
          </Pagination>
        </CardFooter>
      </Card>

      <!-- Student List -->
      <Card
        class="min-h-screen"
        :class="{
          'col-span-1 md:col-span-5': studentMaximized,
          'col-span-1 md:col-span-3': internshipMaximized,
        }"
      >
        <CardHeader class="flex justify-between items-center">
          <div class="flex flex-col">
            <CardTitle class="text-xl capitalize">Student Data</CardTitle>
            <CardDescription>Current status and completion</CardDescription>
          </div>
          <div v-if="isDesktop">
            <Button
              v-if="!studentMaximized"
              @click="toggleStudentMaximize"
              variant="outline"
              ><Maximize
            /></Button>
            <Button v-else variant="outline" disabled><Minimize /></Button>
          </div>
        </CardHeader>
        <CardContent class="flex-1 flex flex-col justify-start">
          <Input
            v-model="studentSearchQuery"
            class="max-w-sm my-2"
            placeholder="Search..."
          />
          <Table>
            <TableHeader>
              <TableRow>
                <TableHead>Name</TableHead>
                <TableHead>NIS</TableHead>
                <TableHead>Email</TableHead>
                <TableHead>Phone</TableHead>
                <TableHead>Gender</TableHead>
                <TableHead>Status</TableHead>
                <TableHead class="text-right">Address</TableHead>
              </TableRow>
            </TableHeader>
            <TableBody>
              <TableRow v-if="isLoading">
                <TableCell colspan="5" class="text-center py-4">
                  Loading Data...
                </TableCell>
              </TableRow>

              <template v-else-if="paginatedStudents.length > 0">
                <TableRow
                  v-for="student in paginatedStudents"
                  :key="student.id"
                  @click="openStudentDetail(student)"
                  class="cursor-pointer hover:bg-gray-50 transition-colors"
                >
                  <TableCell class="font-medium">
                    <div class="flex items-center gap-2">
                      <span>{{ student.user?.name || 'Unknown' }}</span>
                      <Eye class="w-4 h-4 text-gray-400" />
                    </div>
                  </TableCell>
                  <TableCell>
                    {{ student.nis || 'Unknown' }}
                  </TableCell>
                  <TableCell>{{ student.user?.email || 'Unknown' }}</TableCell>
                  <TableCell>{{ student.user?.phone || 'Unknown' }}</TableCell>
                  <TableCell>
                    {{
                      student.user?.gender === 'L'
                        ? 'Male'
                        : student.user?.gender === 'P'
                        ? 'Female'
                        : 'Unknown'
                    }}
                  </TableCell>
                  <TableCell>
                    <Badge
                      :class="student.status ? 'bg-emerald-100 text-emerald-800 border border-emerald-200' : 'bg-gray-100 text-gray-800 border border-gray-200'"
                    >
                      {{ student.status ? 'Active' : 'Inactive' }}
                    </Badge>
                  </TableCell>
                  <TableCell class="text-right"
                    >{{ student.user?.address || 'Unknown' }}
                  </TableCell>
                </TableRow>
              </template>

              <TableRow v-else>
                <TableCell colspan="5" class="text-center py-4">
                  No Data Found, Please try login again
                </TableCell>
              </TableRow>
            </TableBody>
          </Table>
        </CardContent>
        <CardFooter class="flex flex-col items-center gap-4">
          <div class="text-sm text-gray-500">
            Showing
            <span class="font-medium">{{ paginatedStudents.length }}</span>
            of
            <span class="font-medium">{{ filteredStudents.length }}</span>
            students
          </div>

          <!-- Pagination Controls -->
          <Pagination class="gap-2 sm:gap-4 md:gap-8">
            <!-- Mobile -->
            <div class="flex md:hidden gap-2">
              <PaginationItem>
                <PaginationPrevious
                  @click="previousPageStudent"
                  :disabled="!canPreviousPageStudent"
                />
              </PaginationItem>

              <div class="flex items-center mx-2">
                <span class="text-sm"
                  >{{ studentCurrentPage }} / {{ totalPagesStudent }}</span
                >
              </div>

              <PaginationItem>
                <PaginationNext
                  @click="nextPageStudent"
                  :disabled="!canNextPageStudent"
                />
              </PaginationItem>
            </div>

            <!-- Desktop -->
            <div
              class="hidden md:grid md:grid-cols-4 md:gap-4 md:items-center md:w-full"
            >
              <div class="flex gap-12 justify-end">
                <PaginationItem v-if="totalPagesStudent > 2">
                  <PaginationFirst
                    @click="goToPageStudent(1)"
                    :disabled="studentCurrentPage === 1"
                  />
                </PaginationItem>
                <PaginationItem>
                  <PaginationPrevious
                    @click="previousPageStudent"
                    :disabled="!canPreviousPageStudent"
                  />
                </PaginationItem>
              </div>

              <!-- Page Numbers -->
              <div class="col-span-2 flex justify-center space-x-2">
                <template v-for="page in totalPagesStudent" :key="page">
                  <!-- Show first page, last page, and pages around current page -->
                  <PaginationItem
                    v-if="
                      page === 1 ||
                      page === totalPagesStudent ||
                      (page >= studentCurrentPage - 1 &&
                        page <= studentCurrentPage + 1)
                    "
                  >
                    <Button
                      variant="outline"
                      :class="{ 'bg-blue-100': studentCurrentPage === page }"
                      @click="goToPageStudent(page)"
                    >
                      {{ page }}
                    </Button>
                  </PaginationItem>

                  <!-- Show ellipsis where needed -->
                  <PaginationItem
                    v-else-if="
                      (page === 2 && studentCurrentPage > 3) ||
                      (page === totalPagesStudent - 1 &&
                        studentCurrentPage < totalPagesStudent - 2)
                    "
                  >
                    <PaginationEllipsis />
                  </PaginationItem>
                </template>
              </div>

              <div class="flex gap-12 justify-start">
                <PaginationItem>
                  <PaginationNext
                    @click="nextPageStudent"
                    :disabled="!canNextPageStudent"
                  />
                </PaginationItem>
                <PaginationItem v-if="totalPagesStudent > 2">
                  <PaginationLast
                    @click="goToPageStudent(totalPagesStudent)"
                    :disabled="studentCurrentPage === totalPagesStudent"
                  />
                </PaginationItem>
              </div>
            </div>
          </Pagination>
        </CardFooter>
      </Card>
    </div>

    <!-- Student Progress Detail Drawer -->
    <Drawer v-model:open="drawerOpen" direction="right">
      <DrawerContent class="w-full sm:max-w-lg h-full overflow-y-auto">
        <DrawerHeader class="border-b px-6 py-4">
          <div class="flex items-center justify-between">
            <div>
              <DrawerTitle class="text-xl font-semibold">
                {{ selectedStudent?.user?.name || 'Student Details' }}
              </DrawerTitle>
              <DrawerDescription class="text-sm text-gray-500 mt-1">
                Internship Progress & Details
              </DrawerDescription>
            </div>
            <Badge
              v-if="selectedStudent"
              :class="selectedStudent.status ? 'bg-emerald-100 text-emerald-800 border border-emerald-200' : 'bg-gray-100 text-gray-800 border border-gray-200'"
            >
              {{ selectedStudent.status ? 'Active' : 'Inactive' }}
            </Badge>
          </div>
        </DrawerHeader>

        <div class="px-6 py-4">
          <Tabs v-model="activeDrawerTab" defaultValue="overview">
            <TabsList class="grid w-full grid-cols-4">
              <TabsTrigger value="overview">Overview</TabsTrigger>
              <TabsTrigger value="timeline">Timeline</TabsTrigger>
              <TabsTrigger value="materials">Materials</TabsTrigger>
              <TabsTrigger value="actions">Actions</TabsTrigger>
            </TabsList>

            <!-- Overview Tab -->
            <TabsContent value="overview" class="mt-6 space-y-6">
              <!-- 🔴 关键状态摘要 - 老师打开第一眼就看到 -->
              <Card
                :class="{
                  'border-red-200 bg-red-50': getInternshipPhase.blocked,
                  'border-amber-200 bg-amber-50': !getInternshipPhase.blocked && selectedInternship,
                }"
              >
                <CardHeader class="pb-3">
                  <CardTitle class="text-base flex items-center gap-2">
                    <AlertTriangle
                      v-if="getInternshipPhase.blocked"
                      class="w-5 h-5 text-red-600"
                    />
                    <CheckCircle2
                      v-else-if="selectedInternship && !getInternshipPhase.blocked"
                      class="w-5 h-5 text-amber-600"
                    />
                    <AlertCircle
                      v-else
                      class="w-5 h-5 text-gray-400"
                    />
                    {{ getInternshipPhase.blocked ? '⚠️ 当前卡点' : '📊 当前状态' }}
                  </CardTitle>
                </CardHeader>
                <CardContent class="space-y-3">
                  <!-- 有实习记录的情况 -->
                  <div v-if="selectedInternship">
                    <!-- 阶段显示 -->
                    <div class="flex items-center justify-between">
                      <span class="text-sm text-gray-600">当前阶段</span>
                      <Badge
                        :class="{
                          'bg-red-100 text-red-800 border border-red-200': getInternshipPhase.blocked,
                          'bg-emerald-100 text-emerald-800 border border-emerald-200': !getInternshipPhase.blocked && getInternshipPhase.progress < 100,
                          'bg-blue-100 text-blue-800 border border-blue-200': getInternshipPhase.progress >= 100,
                        }"
                      >
                        {{ getInternshipPhase.label }}
                      </Badge>
                    </div>

                    <!-- 进度显示 -->
                    <div class="flex items-center justify-between mt-2">
                      <span class="text-sm text-gray-600">整体进度</span>
                      <span class="text-sm font-medium">{{ getInternshipPhase.progress }}%</span>
                    </div>
                    <div class="w-full bg-gray-200 rounded-full h-2 mt-1">
                      <div
                        class="h-2 rounded-full transition-all duration-500"
                        :class="{
                          'bg-red-400': getInternshipPhase.blocked,
                          'bg-amber-400': !getInternshipPhase.blocked,
                        }"
                        :style="{ width: `${getInternshipPhase.progress}%` }"
                      ></div>
                    </div>

                    <!-- 卡点详情（如果有卡点） -->
                    <div
                      v-if="getInternshipPhase.blocked && pendingActions.length > 0"
                      class="mt-4 pt-3 border-t border-red-200"
                    >
                      <p class="text-sm font-medium text-red-800 mb-2">
                        卡在哪一步：
                      </p>
                      <div
                        class="bg-white rounded-lg p-3 border border-red-100"
                      >
                        <p class="text-sm font-medium text-gray-900">
                          {{ pendingActions[0].title }}
                        </p>
                        <p class="text-xs text-gray-600 mt-1">
                          {{ pendingActions[0].description }}
                        </p>
                        <div class="mt-2 flex items-center gap-2">
                          <Badge
                            :class="getPriorityBadge(pendingActions[0].priority).class"
                          >
                            {{ pendingActions[0].priority === 'high' ? '高优先级' : pendingActions[0].priority === 'medium' ? '中优先级' : '低优先级' }}
                          </Badge>
                          <Button
                            size="sm"
                            class="bg-amber-400 hover:bg-amber-500 text-xs h-7"
                          >
                            <ArrowRight class="w-3 h-3 mr-1" />
                            {{ pendingActions[0].action || '处理' }}
                          </Button>
                        </div>
                      </div>
                    </div>

                    <!-- 下一步建议（没有卡点时） -->
                    <div
                      v-else-if="!getInternshipPhase.blocked && pendingActions.length > 0"
                      class="mt-4 pt-3 border-t border-amber-200"
                    >
                      <p class="text-sm font-medium text-amber-800 mb-2">
                        下一步建议：
                      </p>
                      <div
                        class="bg-white rounded-lg p-3 border border-amber-100"
                      >
                        <p class="text-sm font-medium text-gray-900">
                          {{ pendingActions[0].title }}
                        </p>
                        <p class="text-xs text-gray-600 mt-1">
                          {{ pendingActions[0].description }}
                        </p>
                      </div>
                    </div>
                  </div>

                  <!-- 没有实习记录的情况 -->
                  <div v-else class="text-center py-2">
                    <AlertCircle class="w-8 h-8 text-gray-300 mx-auto mb-2" />
                    <p class="text-sm text-gray-500">该学生暂无实习记录</p>
                    <p class="text-xs text-gray-400 mt-1">请确认学生是否已提交实习申请</p>
                  </div>
                </CardContent>
              </Card>

              <!-- Student Info Card -->
              <Card>
                <CardHeader class="pb-2">
                  <div class="flex items-center gap-2">
                    <User class="w-5 h-5 text-amber-600" />
                    <CardTitle class="text-base">Student Information</CardTitle>
                  </div>
                </CardHeader>
                <CardContent class="space-y-3">
                  <div class="grid grid-cols-2 gap-4">
                    <div class="space-y-1">
                      <span class="text-xs text-gray-500">NIS</span>
                      <p class="text-sm font-medium">{{ selectedStudent?.nis || '-' }}</p>
                    </div>
                    <div class="space-y-1">
                      <span class="text-xs text-gray-500">Gender</span>
                      <p class="text-sm font-medium">
                        {{ selectedStudent?.user?.gender === 'L' ? 'Male' : selectedStudent?.user?.gender === 'P' ? 'Female' : '-' }}
                      </p>
                    </div>
                  </div>
                  <div class="flex items-center gap-2">
                    <Mail class="w-4 h-4 text-gray-400" />
                    <span class="text-sm">{{ selectedStudent?.user?.email || '-' }}</span>
                  </div>
                  <div class="flex items-center gap-2">
                    <Phone class="w-4 h-4 text-gray-400" />
                    <span class="text-sm">{{ selectedStudent?.user?.phone || '-' }}</span>
                  </div>
                  <div class="flex items-start gap-2">
                    <MapPin class="w-4 h-4 text-gray-400 mt-0.5" />
                    <span class="text-sm">{{ selectedStudent?.user?.address || '-' }}</span>
                  </div>
                </CardContent>
              </Card>

              <!-- Internship Progress Card -->
              <Card v-if="selectedInternship">
                <CardHeader class="pb-2">
                  <div class="flex items-center gap-2">
                    <Clock class="w-5 h-5 text-amber-600" />
                    <CardTitle class="text-base">Internship Progress</CardTitle>
                  </div>
                </CardHeader>
                <CardContent class="space-y-4">
                  <!-- Progress Bar -->
                  <div class="space-y-2">
                    <div class="flex justify-between text-sm">
                      <span class="text-gray-500">Overall Progress</span>
                      <span class="font-medium">{{ progressPercentage }}%</span>
                    </div>
                    <div class="w-full bg-gray-200 rounded-full h-2.5">
                      <div
                        class="bg-amber-400 h-2.5 rounded-full transition-all duration-500"
                        :style="{ width: `${progressPercentage}%` }"
                      ></div>
                    </div>
                  </div>

                  <!-- Internship Details -->
                  <div class="grid grid-cols-2 gap-4 pt-2">
                    <div class="space-y-1">
                      <span class="text-xs text-gray-500">Start Date</span>
                      <p class="text-sm font-medium">{{ selectedInternship.start_date || '-' }}</p>
                    </div>
                    <div class="space-y-1">
                      <span class="text-xs text-gray-500">End Date</span>
                      <p class="text-sm font-medium">{{ selectedInternship.end_date || '-' }}</p>
                    </div>
                  </div>

                  <!-- Industry Info -->
                  <div class="pt-2 border-t">
                    <div class="flex items-center gap-2 mb-2">
                      <Building2 class="w-4 h-4 text-gray-400" />
                      <span class="text-xs text-gray-500">Industry / Company</span>
                    </div>
                    <p class="text-sm font-medium">{{ selectedInternship.industry?.name || '-' }}</p>
                    <p class="text-xs text-gray-500 mt-1">{{ selectedInternship.industry?.address || '-' }}</p>
                  </div>

                  <!-- Teacher Info -->
                  <div class="pt-2 border-t">
                    <div class="flex items-center gap-2 mb-2">
                      <User class="w-4 h-4 text-gray-400" />
                      <span class="text-xs text-gray-500">Supervising Teacher</span>
                    </div>
                    <p class="text-sm font-medium">{{ selectedInternship.teacher?.user?.name || 'Not Assigned' }}</p>
                    <p v-if="selectedInternship.teacher" class="text-xs text-gray-500 mt-1">
                      {{ selectedInternship.teacher.user.email || '-' }}
                    </p>
                  </div>
                </CardContent>
              </Card>

              <!-- No Internship Message -->
              <Card v-else>
                <CardContent class="py-8 text-center">
                  <AlertCircle class="w-12 h-12 text-gray-300 mx-auto mb-3" />
                  <p class="text-gray-500">No active internship found for this student.</p>
                </CardContent>
              </Card>

              <!-- Quick Stats -->
              <div v-if="selectedInternship" class="grid grid-cols-3 gap-3">
                <div class="bg-emerald-50 rounded-lg p-3 text-center">
                  <p class="text-2xl font-bold text-emerald-600">{{ timelineEvents.filter(e => e.status === 'completed').length }}</p>
                  <p class="text-xs text-emerald-700">Completed</p>
                </div>
                <div class="bg-amber-50 rounded-lg p-3 text-center">
                  <p class="text-2xl font-bold text-amber-600">{{ timelineEvents.filter(e => e.status === 'in_progress').length }}</p>
                  <p class="text-xs text-amber-700">In Progress</p>
                </div>
                <div class="bg-blue-50 rounded-lg p-3 text-center">
                  <p class="text-2xl font-bold text-blue-600">{{ pendingActions.length }}</p>
                  <p class="text-xs text-blue-700">Pending</p>
                </div>
              </div>
            </TabsContent>

            <!-- Timeline Tab -->
            <TabsContent value="timeline" class="mt-6">
              <div class="space-y-1">
                <div
                  v-for="(event, index) in timelineEvents"
                  :key="event.id"
                  class="relative flex gap-4"
                >
                  <!-- Timeline Line -->
                  <div
                    v-if="index < timelineEvents.length - 1"
                    class="absolute left-3 top-8 w-0.5 h-full"
                    :class="{
                      'bg-emerald-200': event.status === 'completed',
                      'bg-red-200': event.status === 'blocked',
                      'bg-gray-200': event.status === 'upcoming' || event.status === 'in_progress',
                    }"
                  ></div>

                  <!-- Icon Circle -->
                  <div
                    class="relative z-10 flex-shrink-0 w-7 h-7 rounded-full flex items-center justify-center"
                    :class="{
                      'bg-emerald-100': event.status === 'completed',
                      'bg-red-100': event.status === 'blocked',
                      'bg-amber-100': event.status === 'in_progress',
                      'bg-gray-100': event.status === 'upcoming',
                    }"
                  >
                    <CheckCircle2
                      v-if="event.status === 'completed'"
                      class="w-4 h-4 text-emerald-600"
                    />
                    <XCircle
                      v-else-if="event.status === 'blocked'"
                      class="w-4 h-4 text-red-600"
                    />
                    <Clock
                      v-else-if="event.status === 'in_progress'"
                      class="w-4 h-4 text-amber-600 animate-pulse"
                    />
                    <ChevronRight
                      v-else
                      class="w-4 h-4 text-gray-400"
                    />
                  </div>

                  <!-- Content -->
                  <div class="flex-1 pb-6">
                    <div class="flex items-center justify-between">
                      <h4
                        class="text-sm font-medium"
                        :class="{
                          'text-emerald-900': event.status === 'completed',
                          'text-red-900': event.status === 'blocked',
                          'text-amber-900': event.status === 'in_progress',
                          'text-gray-600': event.status === 'upcoming',
                        }"
                      >
                        {{ event.title }}
                      </h4>
                      <Badge
                        size="sm"
                        :class="{
                          'bg-emerald-100 text-emerald-700 border border-emerald-200': event.status === 'completed',
                          'bg-red-100 text-red-700 border border-red-200': event.status === 'blocked',
                          'bg-amber-100 text-amber-700 border border-amber-200': event.status === 'in_progress',
                          'bg-gray-100 text-gray-600 border border-gray-200': event.status === 'upcoming',
                        }"
                      >
                        {{ 
                          event.status === 'completed' ? '已完成' : 
                          event.status === 'blocked' ? '🔴 卡点' :
                          event.status === 'in_progress' ? '进行中' : '即将到来' 
                        }}
                      </Badge>
                    </div>
                    <p class="text-xs text-gray-500 mt-1">{{ event.date }}</p>
                    <p class="text-sm text-gray-600 mt-2">{{ event.description }}</p>
                  </div>
                </div>
              </div>

              <div v-if="timelineEvents.length === 0" class="text-center py-8">
                <Clock class="w-12 h-12 text-gray-300 mx-auto mb-3" />
                <p class="text-gray-500">暂无时间线记录</p>
              </div>
            </TabsContent>

            <!-- Materials Tab -->
            <TabsContent value="materials" class="mt-6">
              <!-- 提示：只显示真实提交的材料 -->
              <div v-if="selectedInternship" class="mb-4 p-3 bg-blue-50 rounded-lg border border-blue-100">
                <p class="text-xs text-blue-700">
                  📋 此处仅显示系统中实际存在的材料。如需查看更多材料，请联系学生确认是否已提交。
                </p>
              </div>

              <div class="space-y-3">
                <div
                  v-for="material in submittedMaterials"
                  :key="material.id"
                  class="border rounded-lg p-4 hover:border-amber-200 transition-colors"
                >
                  <div class="flex items-start justify-between">
                    <div class="flex items-start gap-3">
                      <div class="bg-amber-50 rounded-lg p-2">
                        <FileText class="w-5 h-5 text-amber-600" />
                      </div>
                      <div>
                        <h4 class="text-sm font-medium text-gray-900">{{ material.title }}</h4>
                        <p class="text-xs text-gray-500 mt-1">{{ material.type }}</p>
                        <p class="text-xs text-gray-400 mt-1">提交状态：{{ material.submittedAt }}</p>
                      </div>
                    </div>
                    <Badge
                      :class="{
                        'bg-emerald-100 text-emerald-700 border border-emerald-200': material.status === 'reviewed',
                        'bg-amber-100 text-amber-700 border border-amber-200': material.status === 'submitted',
                      }"
                    >
                      {{ material.status === 'reviewed' ? '已审阅' : '已提交' }}
                    </Badge>
                  </div>
                  <div class="mt-3 pt-3 border-t">
                    <a
                      :href="material.fileUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      v-if="material.fileUrl !== '#'"
                      class="inline-flex items-center gap-1.5 text-sm text-amber-600 hover:text-amber-700"
                    >
                      <ExternalLink class="w-4 h-4" />
                      查看文档
                    </a>
                    <span
                      v-else
                      class="inline-flex items-center gap-1.5 text-sm text-gray-400"
                    >
                      <ExternalLink class="w-4 h-4" />
                      文档暂不可用
                    </span>
                  </div>
                </div>
              </div>

              <div v-if="submittedMaterials.length === 0" class="text-center py-8">
                <FileText class="w-12 h-12 text-gray-300 mx-auto mb-3" />
                <p class="text-gray-500">暂无提交的材料</p>
                <p class="text-xs text-gray-400 mt-1">请确认学生是否已提交实习协议</p>
              </div>
            </TabsContent>

            <!-- Actions Tab -->
            <TabsContent value="actions" class="mt-6">
              <!-- 待办数量统计 -->
              <div v-if="pendingActions.length > 0" class="mb-4 flex items-center gap-2">
                <Badge
                  :class="pendingActions.some(a => a.priority === 'high') 
                    ? 'bg-red-100 text-red-700 border border-red-200' 
                    : 'bg-amber-100 text-amber-700 border border-amber-200'"
                >
                  {{ pendingActions.length }} 个待办
                </Badge>
                <span v-if="pendingActions.some(a => a.blockedAt)" class="text-xs text-red-600">
                  ⚠️ 包含卡点
                </span>
              </div>

              <div class="space-y-3">
                <div
                  v-for="action in pendingActions"
                  :key="action.id"
                  class="border rounded-lg p-4 transition-colors"
                  :class="{
                    'border-red-200 bg-red-50': action.blockedAt,
                    'hover:border-amber-200': !action.blockedAt,
                  }"
                >
                  <div class="flex items-start justify-between">
                    <div class="flex items-start gap-3">
                      <div
                        class="rounded-lg p-2"
                        :class="{
                          'bg-red-100': action.priority === 'high',
                          'bg-amber-50': action.priority === 'medium',
                          'bg-blue-50': action.priority === 'low',
                        }"
                      >
                        <AlertTriangle
                          v-if="action.priority === 'high'"
                          class="w-5 h-5 text-red-600"
                        />
                        <Clock
                          v-else-if="action.priority === 'medium'"
                          class="w-5 h-5 text-amber-600"
                        />
                        <CheckCircle2
                          v-else
                          class="w-5 h-5 text-blue-600"
                        />
                      </div>
                      <div class="flex-1">
                        <h4 class="text-sm font-medium text-gray-900">{{ action.title }}</h4>
                        <p class="text-xs text-gray-600 mt-1">{{ action.description }}</p>
                        
                        <!-- 卡点位置 -->
                        <div v-if="action.blockedAt" class="mt-2">
                          <Badge class="bg-red-100 text-red-700 border border-red-200">
                            🚫 卡点：{{ action.blockedAt }}
                          </Badge>
                        </div>
                      </div>
                    </div>
                    <Badge
                      :class="getPriorityBadge(action.priority).class"
                    >
                      {{ 
                        action.priority === 'high' ? '🔴 高优' : 
                        action.priority === 'medium' ? '🟡 中优' : '🔵 低优' 
                      }}
                    </Badge>
                  </div>
                  <div class="mt-3 pt-3 border-t">
                    <Button
                      size="sm"
                      class="bg-amber-400 hover:bg-amber-500"
                    >
                      <ArrowRight class="w-4 h-4 mr-1.5" />
                      {{ action.action || '处理' }}
                    </Button>
                  </div>
                </div>
              </div>

              <div v-if="pendingActions.length === 0" class="text-center py-8">
                <CheckCircle2 class="w-12 h-12 text-emerald-300 mx-auto mb-3" />
                <p class="text-gray-500">暂无待办事项</p>
                <p class="text-xs text-gray-400 mt-1">该学生实习进展顺利，继续保持关注</p>
              </div>
            </TabsContent>
          </Tabs>
        </div>

        <DrawerFooter class="border-t px-6 py-4">
          <div class="flex gap-3">
            <Button
              variant="outline"
              class="flex-1"
              @click="closeDrawer"
            >
              Close
            </Button>
            <Button
              class="flex-1 bg-amber-400 hover:bg-amber-500"
              v-if="selectedInternship"
            >
              <Eye class="w-4 h-4 mr-1.5" />
              Full Report
            </Button>
          </div>
        </DrawerFooter>
      </DrawerContent>
    </Drawer>
  </RoleGuard>
</template>
