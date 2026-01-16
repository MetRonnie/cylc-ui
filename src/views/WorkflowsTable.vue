<!--
Copyright (C) Earth Sciences New Zealand & British Crown (Met Office) & Contributors.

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
  <v-container
    fill-height
    fluid
    class="pa-0"
  >
    <v-row no-gutters>
      <v-col>
        <v-data-table
          :headers="displayHeaders"
          :items="workflowsTable"
          hover
          data-cy="workflows-table"
          style="font-size: 1rem;"
        >
          <template #header.icon>
            <v-btn
              icon
              size="small"
              density="comfortable"
              variant="text"
              v-tooltip="'Table settings'"
            >
              <v-icon :icon="icons.mdiCog"/>
              <v-menu
                activator="parent"
                :close-on-content-click="false"
              >
                <v-card>
                  <v-list
                    v-model:selected="displayHeadersList"
                    selectable
                    select-strategy="independent"
                    density="compact"
                  >
                    <v-list-subheader>Columns</v-list-subheader>
                    <template
                      v-for="header in headers"
                      :key="header.key"
                    >
                      <v-checkbox-list-item
                        v-if="header.hideable"
                        :title="header.title"
                        :value="header.key"
                      />
                    </template>
                  </v-list>
                </v-card>
              </v-menu>
            </v-btn>
          </template>
          <template #item="{ props, item }">
            <v-defaults-provider
              :defaults="{
                VTooltip: {
                  openDelay: 200,
                },
              }"
            >
              <v-data-table-row
                v-bind="props"
                @click="viewWorkflow(item)"
                class="cursor-pointer"
              >
                <template #item.icon="{ item }">
                  <WorkflowIcon
                    :status="item.node.status"
                    v-command-menu="item"
                  />
                </template>
                <template #item.node.lastUpdated="{ value }">
                  <span v-if="value">
                    {{ formatDatetime(new Date(value * 1000)) }}
                    <v-tooltip>
                      {{ displayLastUpdate(value, now) }}
                    </v-tooltip>
                  </span>
                </template>
              </v-data-table-row>
            </v-defaults-provider>
          </template>
        </v-data-table>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import { computed } from 'vue'
import { useLocalStorage } from '@vueuse/core'
import { mapState, mapGetters } from 'vuex'
import { i18n } from '@/i18n'
import { mdiCog, mdiTable } from '@mdi/js'
import SubscriptionQuery from '@/model/SubscriptionQuery.model'
import subscriptionComponentMixin from '@/mixins/subscriptionComponent'
import WorkflowIcon from '@/components/cylc/gscan/WorkflowIcon.vue'
import VCheckboxListItem from '@/components/cylc/VCheckboxListItem.vue'
import gql from 'graphql-tag'
import { formatDatetime, humanDuration } from '@/utils/datetime'

const QUERY = gql`
subscription Workflow {
  deltas {
    id
    added {
      workflow {
        ...WorkflowData
      }
    }
    updated (stripNull: true) {
      workflow {
        ...WorkflowData
      }
    }
    pruned {
      workflow
    }
  }
}

fragment WorkflowData on Workflow {
  id
  status
  cylcVersion
  owner
  host
  port
  lastUpdated
}
`

export default {
  name: 'WorkflowsTable',

  mixins: [
    subscriptionComponentMixin,
  ],

  components: {
    WorkflowIcon,
    VCheckboxListItem,
  },

  setup () {
    const headers = [
      {
        title: '',
        key: 'icon',
        sortable: false,
      },
      {
        title: i18n.global.t('Workflows.tableColumnName'),
        key: 'tokens.workflow',
        sortable: true,
      },
      {
        title: 'Status',
        key: 'node.status',
        sortable: true,
        hideable: true,
      },
      {
        title: 'Cylc Version',
        key: 'node.cylcVersion',
        sortable: true,
        hideable: true,
      },
      {
        title: i18n.global.t('Workflows.tableColumnOwner'),
        key: 'node.owner',
        sortable: true,
        hideable: true,
      },
      {
        title: i18n.global.t('Workflows.tableColumnHost'),
        key: 'node.host',
        sortable: true,
        hideable: true,
      },
      {
        title: i18n.global.t('Workflows.tableColumnPort'),
        key: 'node.port',
        sortable: false,
        hideable: true,
      },
      {
        title: 'Last Activity',
        key: 'node.lastUpdated',
        sortable: true,
        hideable: true,
      },
    ]
    const displayHeadersList = useLocalStorage('workflowsTableDisplayCols', headers.map((h) => h.key))
    const displayHeaders = computed(() =>
      headers.filter((h) => displayHeadersList.value.includes(h.key))
    )

    return {
      headers,
      displayHeaders,
      displayHeadersList,
      formatDatetime,
      icons: {
        mdiCog,
        mdiTable,
      },
    }
  },

  data: () => ({
    query: new SubscriptionQuery(
      QUERY,
      {},
      'root',
      [],
      true,
      true
    ),
    now: null,
  }),

  mounted () {
    this.updateDate()
    this.interval = setInterval(this.updateDate, 5000) // 5 second update interval
  },

  beforeUnmount () {
    clearInterval(this.interval)
  },

  computed: {
    ...mapState('workflows', ['cylcTree']),
    ...mapGetters('workflows', ['getNodes']),
    workflows () {
      return this.getNodes('workflow')
    },
    workflowsTable () {
      return Object.values(this.workflows)
    },
  },

  methods: {
    viewWorkflow (workflow) {
      this.$router.push({ path: `/workspace/${workflow.tokens.workflow}` })
    },
    updateDate () {
      this.now = new Date()
    },
    displayLastUpdate (timestamp, now) {
      // NOTE: "now" is provided for reactivity purposes
      // (it ensures this field gets updated)
      if (timestamp) {
        return humanDuration(new Date(timestamp * 1000))
      }
    },
  },
}
</script>
