<template>
    <div class="card chat-box" style="margin-bottom: 0;">
        <div class="chat-search-group">
            <div class="chat-user-group mb-0 d-flex align-items-center">
            </div>
            <div class="drop-item chat-menu user-dot-list" v-if="chat">
                <a href="#" data-bs-toggle="dropdown" aria-expanded="false" class="">
                    <img src="/assets/img/icons/chat-icon-03.svg" alt="img">
                </a>
                <div class="dropdown-menu">
                    <a v-if="canChatBeArchived()"
                       class="dropdown-item"
                       href="javascript:;"
                       @click="chatArchive"
                    >
                        <i class="feather-plus-circle me-2 text-success"></i>
                        {{ getArchiveMessage() }}
                    </a>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import {ChatStatusEnum} from "../Enums/ChatStatusEnum.enum.js";
import {ChatPermissionEnum} from "../Enums/ChatPermissionEnum.enum.js";

export default {
    name: 'ChatTalkHeader',
    props: {
        chat: {
            type: Object,
            required: false
        },
        user: {
            type: Object,
            required: true
        }
    },
    mounted() {},
    computed: {},
    methods: {
        canChatBeArchived() {
            return can(ChatPermissionEnum.UPDATE);
        },
        chatArchive() {
            this.$emit('chatUpdate', {
                status: this.chat.status === ChatStatusEnum.ACTIVE ? ChatStatusEnum.ARCHIVED : ChatStatusEnum.ACTIVE
            });
        },
        getArchiveMessage() {
            return this.chat.status === ChatStatusEnum.ACTIVE ? trans('chats.archive_chat') : trans('chats.unarchive_chat')
        }
    }
};
</script>
