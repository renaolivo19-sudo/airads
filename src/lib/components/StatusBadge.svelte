<script lang="ts">
  export let status: string;

  function color(s: string) {
    if (s === 'For Approval') return '#FCFF39';  // yellow
    if (s === 'Active') return '#13b500';        // GREEN (fixed)
    if (s === 'Completed') return '#FFB602';     // Orange
    if (s === 'Rejected') return '#d50000';      // red
    return '#999';
  }
</script>

<span
  class="badge"
  style="background:{color(status)}"
>
  {status}
</span>

<style>
  .badge{
    padding:4px 12px;
    border-radius:12px;
    font-weight:700;
    font-size:12px;
    color:#000;   
  }
</style>