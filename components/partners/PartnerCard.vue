<template>
	<div
		class="group relative min-w-0 overflow-hidden rounded-2xl border border-slate-200 bg-white transition-colors duration-200 hover:border-slate-300 dark:border-slate-800 dark:bg-slate-950 dark:hover:border-slate-700"
	>
		<button
			type="button"
			class="flex h-full min-h-46 w-full min-w-0 flex-col gap-4 p-6 text-left"
			@click="onActivate"
		>
			<div class="flex min-h-5 w-full flex-wrap justify-end gap-2 pl-6">
				<UBadge
					v-if="partner.section === 'COMMUNITY' && partner.kind"
					color="neutral"
					variant="subtle"
					size="sm"
				>
					{{ t(`content.partners.kinds.${partner.kind}`) }}
				</UBadge>
				<UTooltip
					v-if="partner.archived"
					:text="t('content.partners.archived.tooltip')"
				>
					<UBadge color="error" variant="solid" size="sm">
						{{ t('content.partners.archived.label') }}
					</UBadge>
				</UTooltip>
			</div>
			<div class="flex w-full min-w-0 items-center gap-4">
				<UAvatar
					:src="partner.avatarUrl || undefined"
					:alt="partner.name"
					size="3xl"
					class="size-14 shrink-0 rounded-lg"
					:class="{ grayscale: partner.archived }"
					:ui="{ root: 'rounded-lg', fallback: 'rounded-lg' }"
				/>
				<h3
					class="min-w-0 flex-1 truncate text-xl text-slate-950 dark:text-white"
				>
					{{ partner.name }}
				</h3>
				<UIcon
					name="i-lucide-chevron-right"
					class="size-4 shrink-0 text-slate-400 dark:text-slate-500"
				/>
			</div>
			<p
				v-if="partner.summary"
				class="line-clamp-2 text-sm leading-6 text-slate-500 dark:text-slate-400"
			>
				{{ partner.summary }}
			</p>
		</button>

		<UButton
			v-if="partner.canEdit"
			type="button"
			color="neutral"
			variant="link"
			size="xs"
			icon="i-lucide-pencil"
			:aria-label="t('admin.actions.edit')"
			class="absolute left-3 top-3 z-20"
			@click.stop="onActivate"
		/>
	</div>
</template>

<script setup lang="ts">
import type { PartnerSummary } from '~/utils/community/partners'

interface PartnerCardProps {
	partner: PartnerSummary
}

const props = defineProps<PartnerCardProps>()
const emit = defineEmits<{
	open: [partner: PartnerSummary]
}>()

const { t } = useI18n()

const onActivate = (): void => {
	emit('open', props.partner)
}
</script>
