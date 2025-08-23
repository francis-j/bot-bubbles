<script lang="ts">
    let { chatState } = $props();

    const getPlaceholder = () => {
        return chatState === "started"
            ? "Type a message"
            : "Start a conversation";
    }
</script>

<div class="input-area">
    <div
        id="prompt"
        contenteditable="true"
        translate="no"
        class="bg-white drop-shadow-md rounded-3xl py-3 px-5 w-168 min-h-24 text-teal-900
            focus:outline-1 focus:outline-teal-300">
        <p>{getPlaceholder()}</p>
    </div>
</div>