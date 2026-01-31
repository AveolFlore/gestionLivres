<script setup>
import AsideComponent from '@/components/asideComponent.vue';
import BookView from '@/views/BookView.vue';
import HomeView from '@/views/HomeView.vue';
import ReportView from '@/views/ReportView.vue';
import SettingView from '@/views/SettingView.vue';
import UserView from '@/views/UserView.vue';
import { ref } from 'vue';

//Cette variable stocke le menu courant , c'est à dire l'élémznt sur lequel on a cliqué. 
const currentMenu = ref('home')

const changeComponent = (menu) => {
    //sachant que le paramètre menu est le titre du li sur lequel on a cliqué

    currentMenu.value = menu.valeur

}
</script>


<template>

    <div class="container">
        <AsideComponent :active="currentMenu" @send-menu="changeComponent" />

        <main>


            <!-- en fonction du menu courant, on décide d'afficher la page de ce menu -->
            <HomeView v-if="currentMenu == 'home'" />
            <BookView v-if="currentMenu == 'books'" />
            <ReportView v-if="currentMenu == 'reports'" />
            <SettingView v-if="currentMenu == 'settings'" />
            <UserView v-if="currentMenu == 'users'" />
        </main>
    </div>

</template>


<style scoped></style>