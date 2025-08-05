<script setup>
import EmployeeSearchWidget from '@/components/information/employee/employeeSearchWidget.vue';
import EmployeeListWidget from '@/components/information/employee/employeeListWidget.vue';
import EmployeeRegistWidget from '@/components/information/employee/employeeRegistWidget.vue';

import { onUnmounted } from 'vue';

onUnmounted(() => {
  console.log('employee.vue unmounted!');
});
</script>

<template>
    <section class="employee-container">
      <div class="flex justify-end mb-4">
        <ButtonGroup>
          <Button label="Save" icon="pi pi-check" />
          <Button label="Delete" icon="pi pi-trash" />
          <Button label="Cancel" icon="pi pi-times" />
        </ButtonGroup>
      </div>
      <EmployeeSearchWidget />
      <EmployeeListWidget />
      <EmployeeRegistWidget />
    </section>
  </template>
  
