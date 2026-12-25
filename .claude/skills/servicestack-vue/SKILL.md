---
name: servicestack-vue
description: Build Vue 3 UI that calls ServiceStack APIs with @servicestack/client and @servicestack/vue. Use when a page or component needs to load or save data, show API errors, render forms, inputs, data grids or CRUD screens, upload files, or check the signed in user.
---

# ServiceStack Vue UI

`AGENTS.md` has the rules for this project. Follow it where it differs from this skill.

All APIs are called with the generated Request DTOs. `AGENTS.md` has their location and how to update them. Never edit them by hand.

These examples use TypeScript in a `.vue` file. In `.mjs` components use the same code without the types, with the markup in `template` and the state returned from `setup()`.

## Choose the simplest option

| Need | Use |
|---|---|
| Full CRUD screen for a table | `<AutoQueryGrid type="Booking" />` |
| Form for any API | `<AutoForm type="Hello" @success="..." />` |
| Create form | `<AutoCreateForm type="CreateBooking" @done="..." @save="..." />` |
| Edit form, with delete | `<AutoEditForm v-model="booking" type="UpdateBooking" deleteType="DeleteBooking" @done="..." @save="..." />` |
| Custom form | Input components, below |
| Table of results | `<DataGrid :items="bookings" />` |

The components are registered globally, so don't need to be imported. `AutoQueryGrid` only shows what the signed in user can access. Customize columns with `selected-columns`, `visible-from` and the `#field` and `#field-header` slots.

Grids and Auto forms are generated from the API's metadata, so change labels, input types and validation on the C# DTOs.

## Call APIs

Use the client from `useClient()`. Its `api`, `apiVoid` and `apiForm` methods **never throw**, so don't use `try/catch`. They return either a `response` or an `error`:

```vue
<template>
    <form @submit.prevent="onSubmit">
        <ErrorSummary except="name,roomType" />
        <TextInput id="name" v-model="request.name" />
        <SelectInput id="roomType" v-model="request.roomType" :values="Object.values(RoomType)" />
        <PrimaryButton :disabled="client.loading.value">Save</PrimaryButton>
    </form>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useClient } from '@servicestack/vue'
import { CreateBooking, RoomType } from '@/lib/dtos'

const emit = defineEmits<{ done: [id: string] }>()
const client = useClient()
const request = ref(new CreateBooking({ roomType: RoomType.Single, roomNumber: 1, cost: 100, bookingStartDate: new Date().toISOString() }))

async function onSubmit() {
    const api = await client.api(request.value)
    if (api.succeeded) emit('done', api.response!.id!)
}
</script>
```

- `useClient()` shares its loading and error state with the inputs in the component. Errors for a field are shown next to the input with the same `id`, and `ErrorSummary` shows the rest. `except` lists the fields that show their own errors
- Validation is on the C# Request DTO. Don't repeat it in the UI
- Use `apiVoid` for APIs that return nothing (`IReturnVoid`), like most Delete APIs
- Use `apiForm(new CreateContact(), new FormData(form))` with an empty Request DTO for file uploads
- Query APIs return `response.results`. `response.total` is 0 unless you send `include: 'total'`

To load data that updates when its props change:

```vue
<template>
    <ErrorSummary v-if="api.error" :status="api.error" />
    <b v-else>{{ api.response?.result ?? 'Loading...' }}</b>
</template>

<script setup lang="ts">
import { useClient } from '@servicestack/vue'
import { Hello } from '@/lib/dtos'

const props = defineProps<{ name: string }>()
const client = useClient()
const api = client.swrEffect(() => new Hello({ name: props.name }))
</script>
```

## Authentication

`useAuth()` has the signed in `user`, `isAuthenticated` and `hasRole()`. This only controls what's displayed: the API also needs its own auth attribute.

Docs and examples for all components: [docs.servicestack.net/vue](https://docs.servicestack.net/vue/)
