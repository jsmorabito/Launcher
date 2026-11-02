<script lang="ts">
  import type { ExtensionContext } from 'launcher-sdk/view';
  import type { ILogService } from 'launcher-sdk/contracts';

  // `context` is passed from main.ts so this component can read
  // `context.preferences.*` and subscribe to preference changes. Never
  // construct a second ExtensionContext in a child component — that
  // attaches duplicate focus listeners and breaks extensionId injection.
  interface Props {
    context: ExtensionContext;
    logger: ILogService;
  }
  let { context, logger }: Props = $props();

  // The extension can pass context via URL params before navigating here
  const params = new URLSearchParams(window.location.search);
  let selectedTitle = $state(params.get('title') ?? 'Detail View');

  // Demo: read the `maxResults` preference and log the current value on
  // mount. Replace with your own preference-dependent UI.
  logger.info(
    'Probe DetailView mounted with maxResults = ' + String(context.preferences.maxResults ?? 10),
  );
</script>

<div class="container">
  <div class="header">
    <div class="back-link">
      <launcher-icon name="arrow-left" size="16"></launcher-icon>
      <span>Back</span>
    </div>
    <h1>{selectedTitle}</h1>
    <p class="subtitle">Probe</p>
  </div>

  <div class="content">
    <div class="placeholder">
      <launcher-icon name="info" size="24"></launcher-icon>
      <p>Replace this with your detail content.</p>
    </div>
  </div>
</div>

<style>
  .container {
    padding: var(--space-6);
    height: 100%;
    display: flex;
    flex-direction: column;
    background: var(--color-bg);
    color: var(--color-text);
    font-family: var(--font-ui);
  }

  .header {
    margin-bottom: var(--space-8);
  }

  .back-link {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    color: var(--color-text-muted);
    font-size: var(--font-size-sm);
    margin-bottom: var(--space-4);
    cursor: pointer;
    transition: color var(--transition-fast);
  }

  .back-link:hover {
    color: var(--color-text);
  }

  h1 {
    font-size: var(--font-size-3xl);
    font-weight: 700;
    margin: 0 0 var(--space-1) 0;
  }

  .subtitle {
    color: var(--color-accent);
    font-size: var(--font-size-xs);
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .content {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    border: 1px dashed var(--color-border);
    border-radius: var(--radius-lg);
    background: var(--color-bg-subtle);
  }

  .placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--space-3);
    color: var(--color-text-faint);
    text-align: center;
  }
</style>
