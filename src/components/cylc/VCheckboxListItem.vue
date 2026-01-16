<!--
Copyright (C) NIWA & British Crown (Met Office) & Contributors.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
-->

<template>
  <v-list-item
    ref="list-item"
    class="v-checkbox-list-item"
  >
    <template #prepend="{ isSelected, select }">
      <v-list-item-action start>
        <v-checkbox-btn
          :model-value="isSelected"
          @update:model-value="select"
          :ripple="false"
          density="compact"
        />
      </v-list-item-action>
    </template>
  </v-list-item>
</template>

<style lang="scss">
.v-checkbox-list-item {
  .v-list-item__overlay {
    // Turn off the selected item bg color as the checkbox provides sufficient feedback
    --v-activated-opacity: 0;
  }
  .v-list-item-action--start {
    // Turn off hover effect on checkbox as we already have hover on the whole item
    --v-hover-opacity: 0;
    // Fix alignment - https://github.com/vuetifyjs/vuetify/issues/22686
    margin-inline-start: -4px;
  }
}
</style>
