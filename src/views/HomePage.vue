<template>
    <ion-page>
        <ion-header :translucent="true">
            <ion-toolbar>
                <ion-title>BTC UT</ion-title>
            </ion-toolbar>
        </ion-header>

        <ion-content :fullscreen="true">
            <div class="main-container">
                <div class="refresh-section">
                    <button class="btn-refresh" @click="refreshData">
                        Refresh
                    </button>
                </div>

                <div
                    v-if="loading"
                    style="text-align: center; margin-top: 20px"
                >
                    <ion-spinner name="dots"></ion-spinner>
                </div>

                <div v-else class="crypto-list">
                    <div
                        v-for="coin in cryptoData"
                        :key="coin.id"
                        class="crypto-row"
                    >
                        <div class="col-rank">
                            <span class="label-text">Rank</span>
                            <span class="value-text">{{ coin.rank }}</span>
                        </div>

                        <div class="col-name">
                            <span class="label-text">{{ coin.name }}</span>
                            <span class="value-text">{{ coin.symbol }}</span>
                        </div>

                        <div class="col-price">
                            <span class="label-text">USD</span>
                            <span class="value-text">{{ coin.price_usd }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </ion-content>
    </ion-page>
</template>

<script setup lang="ts">
import {
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonSpinner,
} from "@ionic/vue";

import { ref, onMounted } from "vue";
import axios from "axios";

const cryptoData = ref<any[]>([]);
const loading = ref(false);

const API = "https://api.coinlore.net/api/tickers/";

const refreshData = async () => {
    loading.value = true;
    try {
        const response = await axios.get(API);
        cryptoData.value = response.data.data;
    } catch (error) {
        alert("gagal mengambil data. periksa koneksi internet anda!");
    } finally {
        loading.value = false;
    }
};

onMounted(() => {
    refreshData();
});
</script>

<style scoped>
.main-container {
    background-color: #ffffff;
    min-height: 100%;
    padding-top: 10px;
}

.refresh-section {
    text-align: center;
    padding-bottom: 15px;
    border-bottom: 1px solid #ccc;
    background-color: #fff;
}

.btn-refresh {
    background-color: #007bff;
    color: #fff;
    border: none;
    border-radius: 5px;
    padding: 10px 25px;
    font-size: 16px;
    font-weight: 500;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.btn-refresh:active {
    background-color: #0056b3;
}

.crypto-row {
    display: flex;
    flex-direction: row;
    background-color: #fff8dc;
    border-bottom: 1px solid #d4c5a3;
    padding: 10px 5px;
    align-items: center;
}

.col-rank {
    width: 20%;
    text-align: center;
    border-right: 1px solid #ece6cf;
}

.col-name {
    width: 40%;
    padding-left: 10px;
}

.col-price {
    width: 40%;
    padding-left: 10px;
}

.label-text {
  display: block;
  font-size: 10px;
  color: #555;
  margin-bottom: 2px;
}

.value-text {
  display: block;
  font-size: 18px;
  font-weight: bold;
  color: #000;
  line-height: 1.2;
}

</style>
