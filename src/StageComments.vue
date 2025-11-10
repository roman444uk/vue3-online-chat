<template>
    <div class="msg-sidebar notifications msg-noti">
        <div class="drop-scroll msg-list-scroll" id="stage-comments-list">
            <ul class="list-box">
                <li v-for="(comment) in dataComments" :key="comment.id">
                    <div class="list-item">
                        <div class="list-left">
                            <div class="avatar flex-shrink-0">
                                <img class="avatar-img rounded-circle"
                                     :src="getAvatarUrl(comment)" alt="User Image"
                                >
                            </div>
                        </div>
                        <div class="list-body">
                            <span class="message-author">
                                {{ comment.user.name }}
                            </span>
                            <span class="message-time">
                                {{ comment.createdAt.datetime }}
                            </span>
                            <div class="clearfix"></div>
                            <span class="message-content" style="white-space: normal;">
                                {{ comment.comment }}
                            </span>
                        </div>
                    </div>
                </li>
            </ul>
        </div>
        <div class="topnav-dropdown-footer" style="height: 64px;">
            <div class="input-group mt-3">
                <div class="form-group local-forms">
                    <label class="focus-label" for="comment">
                        {{ trans('comments.new_comment') }}
                        <span class="login-danger">*</span>
                    </label>
                    <input class="form-control floating"
                           type="text"
                           required="required"
                           v-model="comment"
                           @keydown="onMessageTextKeyDown($event)"
                           @keyup="onMessageTextKeyUp($event)"
                    >
                </div>
                <button class="input-group-text btn btn-primary"
                        @click="sendComment"
                >
                    <i class="fa fa-save"></i>
                </button>
            </div>
        </div>
    </div>
</template>

<script>
import {CommentCommentableTypeEnum} from "../Enums/CommentCommentableTypeEnum.enum.js";

export default {
    name: 'StageComments',
    components: {},
    props: {
        comments: {
            type: Array,
            required: false
        },
        stage: {
            type: Object,
            required: true
        }
    },
    computed: {
        getAvatarUrl() {
            return (comment) => {
                return comment.user.avatarUrl ? comment.user.avatarUrl : '/assets/img/profiles/avatar-05.jpg'
            }
        },
    },
    data() {
        return {
            dataComments: [],
            comment: ''
        };
    },
    mounted() {
        initSlimScroll('stage-comments-list', {
            footerHeight: 64
        });

        let app = this;

        axios.get(route('comment.index', {
            commentable_type: CommentCommentableTypeEnum.STAGE,
            commentable_id: this.stage.id,
        }))
            .then(function (response) {
                if (response.data.data.comments.data.length) {
                    app.dataComments = response.data.data.comments.data;
                }
            })
            .catch(function (error) {
                if (error.response) {
                    showErrorPopupFromResponseData(error.response.data);
                }
            });
    },
    methods: {
        sendComment() {
            if (!this.comment) {
                return;
            }

            let app = this;

            axios.post(route('comment.store', {
                commentable_type: CommentCommentableTypeEnum.STAGE,
                commentable_id: this.stage.id,
                comment: this.comment,
            }))
                .then(function (response) {
                    app.dataComments.push(response.data.data.comment);
                    app.comment = '';
                })
                .catch(function (error) {
                    if (error.response) {
                        showErrorPopupFromResponseData(error.response.data);
                    }
                });
        },
        onMessageTextKeyDown(event) {
            if (event.keyCode === 13) {
                event.preventDefault();
            }
        },
        onMessageTextKeyUp(event) {
            if (event.keyCode === 13) {
                this.sendComment();
            }
        },
    }
};
</script>
