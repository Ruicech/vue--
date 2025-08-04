<template>
    <h3>列表渲染</h3>
    <p v-for="item in names">{{ item }}</p>
    <div v-for="item in result">
        <p>{{ item.title }}</p>
        <img v-bind:src="item.avator" alt="" />
    </div>
    <div></div>
</template>

<script>
export default {
    data() {
        return {
            names: ['Item 1', 'Item 2', 'Item 3'],
            result: [{
                "id": 2261677,
                "title": "鄂尔多斯｜感受一座城市的璀璨夜景 感受一座城市，除了白日里的车水马龙，喧嚣繁华之",
                "avator": "https://pic.qyer.com/avatar/002/25/77/30/200?v=1560226451",
            },
            {
                "id": 2261566,
                "title": "成都这家洞穴暗黑风咖啡厅酷毙了‼️早C晚A走起☕️ 成都天气这么热? 咖啡?人必",
                "avator": "https://pic.qyer.com/avatar/011/07/08/69/200?v=1572185180",
            },
            {
                "id": 2261662,
                "title": "【川西新龙—措卡湖】措卡湖，意为“乱石丛中的黑色海水”，神秘小众 原汁原味。 深",
                "avator": "https://pic.qyer.com/avatar/009/88/48/58/200?v=1507386782",
            },
            ]
        }
    }
};

</script>