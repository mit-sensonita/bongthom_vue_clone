<script setup>
  import JobList from './Job-List.vue';
  import ClassifiedList from './Classified-List.vue';
</script>

<template>
    <td class="midtable" style="vertical-align: top;">
        <table style="width: 100%; border-collapse: collapse;">
            <tr>

                <!-- Job List -->
                <td style="width: 50%; vertical-align: top; border-right: 2px dashed black;">
                    <table style="width: 100%; border-collapse: collapse;">
                        <tr>
                            <td class="bluetitle">
                                Quick View Latest Jobs
                                &nbsp;&nbsp;&nbsp;<span>( <img src="/src/assets//images/hand.gif" alt="New"> = New
                                    )</span>
                            </td>
                        </tr>
                        <tr class="searchrow2">
                            <td>
                                <strong>Search Job Title</strong>
                                <input class="inputbox2" type="text" name="ID" size="3">
                                <input type="submit" value=">" name="btnSearch">
                            </td>
                        </tr>
                        <tr>
                            <td class="joblist2">
                                <ul><JobList/></ul>
                            </td>
                        </tr>
                        <tr>
                            <td class="seeall1"><a href="#">Quick view all active jobs</a></td>
                        </tr>
                    </table>
                </td>
                <!-- //Job List -->

                <!-- Classified List -->
                <td style="width: 50%; vertical-align: top;">
                    <table style="width: 100%; border-collapse: collapse;">
                        <tr>
                            <td class="bluetitle">Quick View Latest Classifieds</td>
                        </tr>
                        <tr class="searchrow2">
                            <td>
                                <strong>Search Classifieds Title</strong>
                                <input class="inputbox2" type="text" name="ID" size="3">
                                <input type="submit" value=">" name="btnSearch">
                            </td>
                        </tr>
                        <tr>
                            <td class="list">
                                <ul><ClassifiedList/></ul>
                            </td>
                        </tr>
                        <tr>
                            <td class="seeall2"><a href="#">Quick view all active classifieds</a></td>
                        </tr>
                    </table>
                </td>
                <!-- //Classified List -->

            </tr>
        </table>
    </td>
</template>