<template>
  <RenderContent
    v-if="!notFound"
    model="page"
    :content="content"
    :api-key="builderioPublicKey"
  />
</template>

<script setup>
import {
  Content as RenderContent,
  fetchOneEntry,
  getBuilderSearchParams,
  isEditing,
  isPreviewing,
} from "@builder.io/sdk-vue";

const route = useRoute();
const requestEvent = useRequestEvent();

const builderioPublicKey = "";

const { data: content, status } = await useAsyncData(
  `builderData-page-${route.path}`,
  () =>
    fetchOneEntry({
      model: "page",
      apiKey: builderioPublicKey,
      options: getBuilderSearchParams(route.query),
      userAttributes: {
        urlPath: route.path,
      },
    })
);

const notFound = ref(false);

watchEffect(() => {
  if (
    (status.value === "success" &&
      !content.value &&
      !isEditing() &&
      !isPreviewing()) ||
    status.value === "error"
  ) {
    notFound.value = true;

    if (requestEvent) {
      setResponseStatus(requestEvent, 404);
    }
  }
});
</script>
