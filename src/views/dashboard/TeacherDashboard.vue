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

// Mock timeline events (based on available data)
const timelineEvents = computed(() => {
  const events = [];

  if (selectedInternship.value?.start_date) {
    events.push({
      id: 1,
      title: 'Internship Started',
      date: selectedInternship.value.start_date,
      description: 'Internship program officially started',
      status: 'completed',
      icon: 'calendar',
    });
  }

  if (selectedInternship.value?.file) {
    events.push({
      id: 2,
      title: 'Document Submitted',
      date: new Date().toISOString().split('T')[0],
      description: 'Cover letter or internship agreement submitted',
      status: 'completed',
      icon: 'file',
    });
  }

  if (selectedInternship.value?.teacher) {
    events.push({
      id: 3,
      title: 'Teacher Assigned',
      date: new Date().toISOString().split('T')[0],
      description: `Supervising teacher: ${selectedInternship.value.teacher?.user?.name || 'Unknown'}`,
      status: 'completed',
      icon: 'user',
    });
  }

  // Add ongoing status
  if (progressPercentage.value > 0 && progressPercentage.value < 100) {
    events.push({
      id: 4,
      title: 'Internship In Progress',
      date: 'Ongoing',
      description: `Currently at ${progressPercentage.value}% completion`,
      status: 'in_progress',
      icon: 'clock',
    });
  }

  if (selectedInternship.value?.end_date) {
    events.push({
      id: 5,
      title: 'Expected Completion',
      date: selectedInternship.value.end_date,
      description: 'Internship program scheduled to end',
      status: 'upcoming',
      icon: 'flag',
    });
  }

  return events;
});

// Mock pending actions
const pendingActions = computed(() => {
  const actions = [];

  if (!selectedInternship.value?.teacher) {
    actions.push({
      id: 1,
      title: 'Assign Supervising Teacher',
      description: 'This student does not have a supervising teacher assigned yet.',
      priority: 'high',
      type: 'assignment',
    });
  }

  if (!selectedInternship.value?.file) {
    actions.push({
      id: 2,
      title: 'Review Submitted Documents',
      description: 'Student has not submitted the internship agreement/cover letter yet.',
      priority: 'medium',
      type: 'review',
    });
  }

  if (progressPercentage.value >= 50 && progressPercentage.value < 100) {
    actions.push({
      id: 3,
      title: 'Mid-term Evaluation Due',
      description: 'Schedule a mid-term progress review meeting with the student.',
      priority: 'medium',
      type: 'evaluation',
    });
  }

  if (progressPercentage.value >= 90) {
    actions.push({
      id: 4,
      title: 'Final Report Review',
      description: 'Prepare for final internship report review and assessment.',
      priority: 'high',
      type: 'review',
    });
  }

  return actions;
});

// Mock submitted materials
const submittedMaterials = computed(() => {
  const materials = [];

  if (selectedInternship.value?.file) {
    materials.push({
      id: 1,
      title: 'Internship Agreement / Cover Letter',
      type: 'PDF Document',
      status: 'submitted',
      submittedAt: 'Recent',
      fileUrl: getFullFileUrl(selectedInternship.value.file),
    });
  }

  // Add mock materials based on progress
  if (progressPercentage.value >= 30) {
    materials.push({
      id: 2,
      title: 'Weekly Progress Report - Week 1-4',
      type: 'PDF Document',
      status: 'reviewed',
      submittedAt: '2 weeks ago',
      fileUrl: '#',
    });
  }

  if (progressPercentage.value >= 60) {
    materials.push({
      id: 3,
      title: 'Mid-term Internship Report',
      type: 'PDF Document',
      status: 'submitted',
      submittedAt: '1 week ago',
      fileUrl: '#',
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
                    class="absolute left-3 top-8 w-0.5 h-full bg-gray-200"
                  ></div>

                  <!-- Icon Circle -->
                  <div
                    class="relative z-10 flex-shrink-0 w-7 h-7 rounded-full flex items-center justify-center"
                    :class="{
                      'bg-emerald-100': event.status === 'completed',
                      'bg-amber-100': event.status === 'in_progress',
                      'bg-gray-100': event.status === 'upcoming',
                    }"
                  >
                    <CheckCircle2
                      v-if="event.status === 'completed'"
                      class="w-4 h-4 text-emerald-600"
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
                          'bg-amber-100 text-amber-700 border border-amber-200': event.status === 'in_progress',
                          'bg-gray-100 text-gray-600 border border-gray-200': event.status === 'upcoming',
                        }"
                      >
                        {{ event.status === 'completed' ? 'Done' : event.status === 'in_progress' ? 'Active' : 'Upcoming' }}
                      </Badge>
                    </div>
                    <p class="text-xs text-gray-500 mt-1">{{ event.date }}</p>
                    <p class="text-sm text-gray-600 mt-2">{{ event.description }}</p>
                  </div>
                </div>
              </div>

              <div v-if="timelineEvents.length === 0" class="text-center py-8">
                <Clock class="w-12 h-12 text-gray-300 mx-auto mb-3" />
                <p class="text-gray-500">No timeline events available.</p>
              </div>
            </TabsContent>

            <!-- Materials Tab -->
            <TabsContent value="materials" class="mt-6">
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
                        <p class="text-xs text-gray-400 mt-1">Submitted: {{ material.submittedAt }}</p>
                      </div>
                    </div>
                    <Badge
                      :class="{
                        'bg-emerald-100 text-emerald-700 border border-emerald-200': material.status === 'reviewed',
                        'bg-amber-100 text-amber-700 border border-amber-200': material.status === 'submitted',
                      }"
                    >
                      {{ material.status === 'reviewed' ? 'Reviewed' : 'Submitted' }}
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
                      View Document
                    </a>
                    <span
                      v-else
                      class="inline-flex items-center gap-1.5 text-sm text-gray-400"
                    >
                      <ExternalLink class="w-4 h-4" />
                      Document not available
                    </span>
                  </div>
                </div>
              </div>

              <div v-if="submittedMaterials.length === 0" class="text-center py-8">
                <FileText class="w-12 h-12 text-gray-300 mx-auto mb-3" />
                <p class="text-gray-500">No materials submitted yet.</p>
              </div>
            </TabsContent>

            <!-- Actions Tab -->
            <TabsContent value="actions" class="mt-6">
              <div class="space-y-3">
                <div
                  v-for="action in pendingActions"
                  :key="action.id"
                  class="border rounded-lg p-4 hover:border-amber-200 transition-colors"
                >
                  <div class="flex items-start justify-between">
                    <div class="flex items-start gap-3">
                      <div
                        class="rounded-lg p-2"
                        :class="{
                          'bg-red-50': action.priority === 'high',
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
                      <div>
                        <h4 class="text-sm font-medium text-gray-900">{{ action.title }}</h4>
                        <p class="text-xs text-gray-500 mt-1">{{ action.description }}</p>
                      </div>
                    </div>
                    <Badge
                      :class="getPriorityBadge(action.priority).class"
                    >
                      {{ action.priority === 'high' ? 'High' : action.priority === 'medium' ? 'Medium' : 'Low' }}
                    </Badge>
                  </div>
                  <div class="mt-3 pt-3 border-t">
                    <Button
                      size="sm"
                      class="bg-amber-400 hover:bg-amber-500"
                    >
                      <ArrowRight class="w-4 h-4 mr-1.5" />
                      Take Action
                    </Button>
                  </div>
                </div>
              </div>

              <div v-if="pendingActions.length === 0" class="text-center py-8">
                <CheckCircle2 class="w-12 h-12 text-emerald-300 mx-auto mb-3" />
                <p class="text-gray-500">No pending actions. Great job!</p>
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
