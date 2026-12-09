<template>
    <el-aside class="app-aside">
        <el-menu
            class="app-menu"
            active-text-color="#ffd04b"
            :collapse="collapsed"
            :collapse-transition="false"
            :default-active="$route.path"
            router
        >
            <div class="app-menu__toggle" :title="collapsed ? '展开菜单' : '收起菜单'" @click="collapsed = !collapsed">
                <ArrowRightBold v-if="collapsed" color="rgba(255, 255, 255, 0.75)"></ArrowRightBold>
                <ArrowLeftBold v-else color="rgba(255, 255, 255, 0.75)"></ArrowLeftBold>
            </div>

            <div class="app-menu__section" v-show="!collapsed">业务场景</div>

            <el-menu-item v-for="item in businessType" :index="item.path" :key="item.path">
                <el-icon>
                    <component :is="item.icon"></component>
                </el-icon>
                <template #title>{{ item.label }}</template>
            </el-menu-item>

            <div class="github-box">
                <a href="https://github.com/GrapeCityXA/budgeting-case" target="_blank" title="查看 GitHub 源码">
                    <img width="32" src="../assets/github.png" />
                </a>
            </div>
        </el-menu>
    </el-aside>
</template>

<script>
import { defineComponent, reactive, toRefs } from "vue"
import baseSetting from "../config/baseSetting"
import {
    Promotion, Menu, Odometer, Files, DataBoard, ArrowRightBold, ArrowLeftBold
} from "@element-plus/icons-vue"
export default defineComponent({
    components: {
        Promotion, Menu, Odometer, Files, DataBoard, ArrowRightBold, ArrowLeftBold
    },

    setup() {
        const businessType = baseSetting.businessType
        const pageData = reactive({
            collapsed: false,
            businessType,
        })

        return ({
            ...toRefs(pageData),
        })
    }
})
</script>

<style>
.app-aside {
    height: 100%;
    background: var(--brand-gradient);
}

.app-menu {
    height: 100%;
    display: flex;
    flex-direction: column;
    width: 180px;
    padding-top: 4px;
    border-right: none;
    background: transparent !important;
    transition: width 0.2s ease;
}

.app-menu.el-menu--collapse {
    width: 64px;
}

.app-menu .el-menu-item {
    height: 46px;
    line-height: 46px;
    margin: 3px 8px;
    border-radius: 8px;
    color: rgba(255, 255, 255, 0.82);
    transition: all 0.2s ease;
}

.app-menu .el-menu-item:hover {
    background-color: rgba(255, 255, 255, 0.12) !important;
    color: #fff !important;
}

.app-menu .el-menu-item.is-active {
    background-color: rgba(255, 255, 255, 0.18) !important;
    box-shadow: inset 3px 0 0 var(--gold-color);
}

.app-menu.el-menu--collapse .el-menu-item {
    margin: 3px 6px;
}

.app-menu .el-menu-item .el-icon {
    font-size: 18px;
    margin-right: 10px;
}

.app-menu.el-menu--collapse .el-menu-item .el-icon {
    margin-right: 0;
}

.app-menu__toggle {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    height: 40px;
    padding: 0 16px;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.app-menu__toggle:hover {
    background-color: rgba(255, 255, 255, 0.08);
}

.app-menu__toggle svg {
    width: 18px;
    height: 18px;
}

.app-menu.el-menu--collapse .app-menu__toggle {
    justify-content: center;
    padding: 0;
}

.app-menu__section {
    padding: 10px 20px 6px;
    font-size: 12px;
    letter-spacing: 2px;
    color: rgba(255, 255, 255, 0.45);
    user-select: none;
}

.github-box {
    margin-top: auto;
    padding: 16px 0 20px;
    text-align: center;
}

.github-box img {
    opacity: 0.75;
    transition: opacity 0.2s ease;
}

.github-box img:hover {
    opacity: 1;
}
</style>
