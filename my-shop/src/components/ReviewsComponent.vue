<template>
    <div>
        <table>
            <thead>
                <tr>
                    <th>Ім'я</th>
                    <th>Рейтинг </th>
                    <th>Коментар</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(review, index) in reviews": key="index">
                <td>{{ review. Name }}</td>
                <td>{{ review. Rating }}</td>
                <td>{{ review.Comment }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>
<script alone>
    import Papa from 'papaparse'
    export default{
        data() {
            return (
            reviews: [], // Масив для зберігання розпарсених даних
};
}
</script>
created() {
const csvContent = `Сюди встав csv-вміст скопіюй його за https://github.com/JustSmart123/my-shop7.5/blob/main/my-shop7.5/src/assets/reviews.csv;
Papa.parse(csvContent.trim(), {
header: true,
complete: (result) => {
this.reviews = result.data; // Зберігаємо розпарсені дані
},
});
},
Name, Rating, Comment
Іван, 5, Дякую за швидку доставку // Було
[{ Name: Іван', Rating: '5', Comment: "Дякую за швидку доставку
}]//Отримали
