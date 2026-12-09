<script setup lang="ts">
import { Laptop, Maximize, Monitor, MoveHorizontal, Smartphone, Tablet } from "@lucide/vue";
import { useElementSize, useEventListener } from "@vueuse/core";
import { Button } from "@registry/components/Button";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogTitle,
  DialogTrigger,
} from "@registry/components/Dialog";
import { Skeleton } from "@registry/components/Skeleton";
import {
  Tooltip,
  TooltipContent,
  TooltipProvider,
  TooltipTrigger,
} from "@registry/components/Tooltip";
import { cn } from "cn";

const props = defineProps<{ name: string; title: string }>();

/** Widths offered in the floating toolbar. "Fit" fills the stage; `null` means no fixed width. */
const previewDevices = [
  { id: "fit", label: "Fit", width: null, icon: MoveHorizontal },
  { id: "desktop", label: "Desktop", width: 1920, icon: Monitor },
  { id: "laptop", label: "Laptop", width: 1440, icon: Laptop },
  { id: "tablet", label: "Tablet", width: 768, icon: Tablet },
  { id: "phone", label: "Phone", width: 375, icon: Smartphone },
] as const;

type PreviewDeviceId = (typeof previewDevices)[number]["id"];

const open = ref(false);
const deviceId = ref<PreviewDeviceId>("fit");
const device = computed(
  () => previewDevices.find((option) => option.id === deviceId.value) ?? previewDevices[0],
);

const stage = ref<HTMLElement>();
const frame = ref<HTMLIFrameElement>();
const { width: stageWidth } = useElementSize(stage);
// Previews always render at real size, so widths larger than the stage can't be shown without
// zooming out or scrolling. Those devices are disabled instead (0 = not measured yet).
function fits(width: number | null) {
  return width === null || stageWidth.value === 0 || width <= stageWidth.value;
}
const frameWidth = computed(() => device.value.width ?? Math.round(stageWidth.value));
// Shrinking the window below the selected device's width falls back to filling the stage.
watch(stageWidth, () => {
  if (!fits(device.value.width)) deviceId.value = "fit";
});

function selectDevice(option: (typeof previewDevices)[number]) {
  if (fits(option.width)) deviceId.value = option.id;
}

const ready = ref(false);
const failed = ref(false);
watch(open, (isOpen) => {
  if (!isOpen) {
    ready.value = false;
    failed.value = false;
  }
});

// The preview document posts its status once the async preview resolves.
useEventListener("message", (event: MessageEvent) => {
  if (
    event.origin !== window.location.origin ||
    event.source !== frame.value?.contentWindow ||
    event.data?.type !== "registry-preview-status" ||
    event.data.name !== props.name
  )
    return;
  ready.value = event.data.status === "ready";
  failed.value = event.data.status === "error";
});

// The status message may fire before this listener sees it; fall back to the document markers.
function onLoad() {
  const document = frame.value?.contentDocument;
  if (
    document
      ?.querySelector("[data-registry-preview-ready]")
      ?.getAttribute("data-registry-preview-ready") === props.name
  )
    ready.value = true;
  if (document?.querySelector("[data-registry-preview-error]")) failed.value = true;
}
</script>

<template>
  <TooltipProvider>
    <Dialog v-model:open="open">
      <Tooltip>
        <TooltipTrigger as-child>
          <DialogTrigger as-child>
            <Button variant="ghost" size="icon-sm" aria-label="Open fullscreen preview">
              <Maximize />
            </Button>
          </DialogTrigger>
        </TooltipTrigger>
        <TooltipContent>Fullscreen</TooltipContent>
      </Tooltip>

      <DialogContent
        class="top-0 left-0 flex h-dvh w-dvw max-w-none translate-x-0 translate-y-0 flex-col gap-0 rounded-none p-0 ring-0 sm:max-w-none"
      >
        <header class="flex h-12 shrink-0 items-center border-b px-4 pr-12">
          <DialogTitle class="truncate">{{ title }} preview</DialogTitle>
          <DialogDescription class="sr-only">
            The {{ title }} preview rendered at a chosen device width.
          </DialogDescription>
        </header>

        <div class="relative flex min-h-0 flex-1 flex-col p-4 pb-20">
          <div ref="stage" class="relative min-h-0 flex-1 overflow-hidden">
            <div
              class="relative mx-auto h-full overflow-hidden rounded-lg bg-background ring-1 ring-foreground/10 transition-[width] duration-200 ease-out motion-reduce:transition-none"
              :style="device.width === null ? undefined : { width: `${device.width}px` }"
            >
              <iframe
                ref="frame"
                :src="`/preview/${encodeURIComponent(name)}?mode=fullscreen`"
                :title="`${title} preview`"
                class="absolute inset-0 size-full border-0"
                @load="onLoad"
                @error="failed = true"
              />
              <div
                v-if="failed"
                class="absolute inset-0 flex items-center justify-center bg-background p-8 text-sm text-muted-foreground"
              >
                Preview unavailable.
              </div>
              <div
                v-else-if="!ready"
                class="absolute inset-0 flex flex-col items-center justify-center gap-4 bg-background p-8"
              >
                <Skeleton class="h-4 w-2/3 max-w-sm motion-reduce:animate-none" />
                <Skeleton class="h-20 w-full max-w-xs motion-reduce:animate-none" />
                <span class="text-xs text-muted-foreground">Loading preview…</span>
              </div>
            </div>
          </div>

          <div
            role="toolbar"
            aria-label="Preview width"
            class="absolute bottom-4 left-1/2 flex -translate-x-1/2 items-center gap-1 rounded-xl border bg-popover/90 p-1 shadow-lg backdrop-blur"
          >
            <Tooltip v-for="option in previewDevices" :key="option.id">
              <TooltipTrigger as-child>
                <Button
                  variant="ghost"
                  size="icon-sm"
                  :aria-label="option.width ? `${option.label} (${option.width}px)` : option.label"
                  :aria-pressed="option.id === device.id"
                  :aria-disabled="!fits(option.width) || undefined"
                  :class="
                    cn(
                      option.id === device.id && 'bg-accent text-accent-foreground',
                      !fits(option.width) && 'cursor-not-allowed opacity-50 hover:bg-transparent',
                    )
                  "
                  @click="selectDevice(option)"
                >
                  <component :is="option.icon" />
                </Button>
              </TooltipTrigger>
              <TooltipContent>
                <template v-if="!option.width">{{ option.label }} to window</template>
                <template v-else-if="fits(option.width)">
                  {{ option.label }} · {{ option.width }}px
                </template>
                <template v-else>
                  {{ option.label }} needs a window at least {{ option.width }}px wide
                </template>
              </TooltipContent>
            </Tooltip>
            <span class="min-w-16 px-2 text-center text-xs text-muted-foreground tabular-nums">
              {{ frameWidth }}px
            </span>
          </div>
        </div>
      </DialogContent>
    </Dialog>
  </TooltipProvider>
</template>
