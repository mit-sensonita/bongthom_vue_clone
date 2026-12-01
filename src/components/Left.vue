<script setup lang="ts">
import QuickLink from './QuickLink.vue';
import SpecailSchedule from './Specail-Schedule.vue';
import OrganizationType from './Organization-Type.vue';
import OtherAnnouncements from './Other-Announcements.vue';
import OtherServices from './Other-Services.vue';
import RssFiles from './Rss-Files.vue';
</script>

<template>
      <td class="leftside" style="padding-right: 6px">
            <table class="lefttable">

                <!-- Logo -->
                <tr>
                    <td><img src="/src/assets//images/key.gif" alt="secure"></td>
                </tr>
                <!-- //Logo -->

                <!-- Title -->
                <tr class="title1">
                    <td>Quick Links</td>
                </tr>
                <!-- //Title -->

                <!-- Search -->
                <tr class="searchrow">
                    <td>
                        BongThom-ID:
                        <input class="inputbox" type="text" name="ID" size="3">
                        <input type="submit" value=">" name="btnSearch">
                    </td>
                </tr>
                <!-- //Search -->

                <!-- Quick Links -->
                <QuickLink/>
                
                <!-- Facebook Row -->
                <tr>
                    <td style="padding: 0px; border-bottom: 7px solid #fff;">
                        <table style="border-collapse: collapse;">
                            <tr>
                                <td class="red-row2 facebook-link-cell">
                                    <img src="/src/assets//images/facebook.jpg" alt="facebook_icon">
                                    <a href="#">See the Bong Thom dot Com Jobs on Facebook</a>
                                </td>
                            </tr>
                        </table>
                    </td>
                </tr>
                <!-- //Facebook Row -->
                <!-- //Quick Links -->

                <!-- Job Quick Lists -->
                <tr class="list1">
                    <td>Job Quick Lists</td>
                </tr>
                <tr>
                    <td style="height: 7px;"></td>
                </tr>

                <!-- Special Schedule -->
                <SpecailSchedule/>
                <!-- //Special Schedule -->
                
                <tr>
                    <td style="height: 7px;"></td>
                </tr>

                <!-- Organization Type -->
                <OrganizationType/>
                <!-- //Organization Type -->

                <tr>
                    <td style="height: 7px;"></td>
                </tr>

                <!-- Other Announcements -->
                <OtherAnnouncements/>
                <!-- //Other Announcements -->

                <tr>
                    <td style="height: 7px;"></td>
                </tr>

                <!-- All Job Categories -->
                <tr class="pinkrow" id="catlink">
                    <td>» <a href="#">All job categories…</a></td>
                </tr>
                <!-- //All Job Categories -->

                <tr>
                    <td style="height: 12px;"></td>
                </tr>

                <!-- Other Services -->
                <OtherServices/>
                <!-- //Other Services -->

                <!-- Banner -->
                <tr>
                    <td
                        style="padding:8px 0; background-color: rgb(255, 235, 239); text-align:center; vertical-align:middle;">
                        <img src="/src/assets//images/bongthom.png" alt="box">
                    </td>
                </tr>
                <!-- //Banner -->

                <tr>
                    <td style="height: 12px;"></td>
                </tr>

                <!-- RSS Files -->
                <tr class="title2" style="color:#800000;">
                    <td>RSS Files</td>
                </tr>
                <RssFiles/>
                <!-- //RSS Files -->

                <tr>
                    <td style="height: 12px;"></td>
                </tr>

                <!-- Note -->
                <tr class="pinkrow">
                    <td>* NOTE: The numbers in brackets above () are the number of announcements containing job
                        positions in that category</td>
                </tr>
                <!-- //Note -->

            </table>
    </td>
</template>