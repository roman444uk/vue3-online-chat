<template>
    <h5 v-if="!dataChatsSorted.length" class="chats-list-empty">
        {{ trans('chats.your_chats_list_empty') }}
    </h5>
    <template v-for="(dataChat, index) in dataChatsSorted" :key="dataChat.id" v-if="dataChatsSorted.length">
        <div :class="chatContainerCssClass(dataChat)"
             @click="chatOpen(dataChat)"
        >
            <div class="img-users call-user" v-if="user.role !== 'doctor'">
                <a href="#" v-if="participant(dataChat)">
                    <img :src="participantDoctorAvatarUrl(dataChat)" alt="img">
                </a>
                <span class="active-users bg-info" v-if="participant(dataChat)"></span>
            </div>
            <div class="chat-users">
                <div class="user-titles d-flex">
                    <h5>{{ chatTitle(dataChat) }}</h5>
                    <div class="chat-user-time">
                        <p>{{ chatLastMessageTime(dataChat) }}</p>
                    </div>
                </div>
                <div class="user-text d-flex">
                    <p style="opacity: 0;">{{ chatSubTitle(dataChat) }}</p>
                    <div class="chat-archived" v-if="isChatArchived(dataChat)">
                        <span>
                            <i class="fa fa-archive"></i>
                        </span>
                    </div>
                    <div class="chat-user-count" v-if="!isChatArchived(dataChat) && dataChat.not_viewed_messages_count > 0">
                        <span>{{ dataChat.not_viewed_messages_count }}</span>
                    </div>
                </div>
            </div>
        </div>
    </template>
</template>

<script>
import {UserRoleEnum} from "../Enums/UserRoleEnum.enum.js";
import {ChatStatusEnum} from "../Enums/ChatStatusEnum.enum.js";

export default {
    name: 'ChatSideTalks',
    props: {
        chat: {
            type: Object,
            required: false
        },
        chats: {
            type: Array,
            required: true
        },
        user: {
            type: Object,
            required: true
        }
    },
    emits :{
        chatOpen: null,
    },
    data() {
        return {
            dataChats: [],
        };
    },
    mounted() {
        let chats = [];

        (this.chats ? this.chats : []).forEach((chat) => {
            chats.push(chat);
        });

        this.dataChats = chats;
    },
    watch: {
        chats: {
            deep: true,
            immediate: true,
            handler(chats) {
                this.dataChats = chats;
            },
        },
    },
    computed: {
        dataChatsSorted() {
            return this.dataChats.sort((chatOne, chatTwo) => {
                let chatOneTimestamp = chatOne.lastMessage ? chatOne.lastMessage.createdAt.timestamp : chatOne.createdAt.timestamp,
                    chatTwoTimestamp = chatTwo.lastMessage ? chatTwo.lastMessage.createdAt.timestamp : chatTwo.createdAt.timestamp;

                if (chatOneTimestamp === chatTwoTimestamp) {
                    return 0;
                }

                return chatOneTimestamp < chatTwoTimestamp ? 1 : -1;
            });
        },
        chatTitle() {
            return (chat) => {
                return chat.title
            }
        },
        chatSubTitle() {
            return (chat) => {
                return chat.title
            }
        },
        participant() {
            return (chat) => {
                return chat.participants ? chat.participants.find((participant) => participant.createdAt !== this.user.id) : null;
            }
        },
        participantDoctor() {
            return (chat) => {
                return chat.participants ? chat.participants.find((participant) => participant.user.role === UserRoleEnum.DOCTOR) : null;
            }
        },
        participantDoctorAvatarUrl() {
            return (chat) => {
                let participant = this.participantDoctor(chat);

                return getObjectValue(participant, 'user.avatarUrl', '/assets/img/profiles/avatar-05.jpg');
            }
        },
        chatLastMessageTime() {
            return (chat) => {
                return chat.lastMessage
                    ? chat.lastMessage.createdAt.time + ' ' + chat.lastMessage.createdAt.date
                    : chat.createdAt.time + ' ' + chat.createdAt.date;
            }
        },
        chatContainerCssClass() {
            return (chat) => {
                return [
                    'chat-user-group d-flex align-items-center',
                    this.chat && this.chat.id === chat.id ? 'selected' : '',
                    chat.status === ChatStatusEnum.ARCHIVED ? 'archived' : 'archived'
                ].join(' ');
            }
        },
        isChatArchived() {
            return (chat) => {
                return chat.status === ChatStatusEnum.ARCHIVED;
            }
        }
    },
    methods: {
        chatOpen: function (chat) {
            this.$emit('chatOpen', chat);
        },
        chatMarkAsViewed(chat) {
            this.dataChats.forEach((dataChat) => {
                if (dataChat.id === chat.id) {
                    dataChat.notViewedMessagesCount = 0;
                }
            });
        },
        newMessage: function (message) {
            this.dataChats.forEach((dataChat) => {
                if (dataChat.id === message.chatId) {
                    dataChat.lastMessage = message;

                    if (message.createdAt !== this.user.id) {
                        dataChat.not_viewed_messages_count += 1;
                    }
                }
            });
        }
    }
};
</script>
<script setup>
</script>
