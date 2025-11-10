<template>
    <div class="top-liv-search top-chat-search">
        <form>
            <div class="chat-search">
                <div class="input-block me-2 mb-0">
                    <input type="text" class="form-control" :placeholder="trans('common.search')">
                    <a class="btn"><img src="/assets/img/icons/search-normal.svg" alt=""></a>
                </div>
                <div class="drop-item chat-menu user-dot-list">
                    <a href="#" data-bs-toggle="dropdown" aria-expanded="false" class="">
                        <img src="/assets/img/icons/chat-icon-03.svg" alt="img">
                    </a>
                    <div class="dropdown-menu" style="">
                        <a class="dropdown-item" href="javascript:;">
                            <div class="remember-me">
                                <label class="custom_check mr-2 mb-0 d-inline-flex remember-me">
                                    {{ trans('chats.display_inactive') }}
                                    <input type="checkbox"
                                           v-model="dataWithoutInitialized"
                                           @change="setChatsFilter('onlyInitialized', !$event.target.checked)"
                                    >
                                    <span class="checkmark"></span>
                                </label>
                            </div>
                        </a>
                        <a class="dropdown-item" href="javascript:;">
                            <div class="remember-me">
                                <label class="custom_check mr-2 mb-0 d-inline-flex remember-me">
                                    {{ trans('chats.display_archived') }}
                                    <input type="checkbox"
                                           v-model="dataWithoutActive"
                                           @change="setChatsFilter('onlyActive', !$event.target.checked)"
                                    >
                                    <span class="checkmark"></span>
                                </label>
                            </div>
                        </a>
                    </div>
                </div>
            </div>
        </form>
    </div>
</template>

<script>
export default {
    name: 'ChatSideSearch',
    props: {
        chatsFilter: {
            type: Object,
            required: false
        },
    },
    data() {
        return {
            dataWithoutActive: true,
            dataWithoutInitialized: true,
        };
    },
    watch: {
        chatsFilter: {
            deep: true,
            immediate: true,
            handler(chatsFilter) {
                this.dataWithoutActive = !chatsFilter.onlyActive;
                this.dataWithoutInitialized = !chatsFilter.onlyInitialized;
            },
        },
    },
    mounted() {

    },
    methods: {
        setChatsFilter(field, value) {
            this.$emit('setChatsFilter', field, value);
        },
    }
};
</script>
