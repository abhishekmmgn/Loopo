<script setup lang="ts">
// People table (loopo, Tables and lists) from Ingot UI (ingotui.com).
// Vue port of the generated React component, checked against it side by side. Fonts: Geist. Icons: Ingot Icons.
import { h, type FunctionalComponent } from "vue";

// Ingot Icons used here, inlined so this file needs no icon package.
function icon(body: string) {
  const C: FunctionalComponent<{ size?: number | string; strokeWidth?: number | string }> = ({ size = 24, strokeWidth = 1.5 }) =>
    h("svg", {
      xmlns: "http://www.w3.org/2000/svg",
      width: size,
      height: size,
      viewBox: "0 0 24 24",
      fill: "none",
      "aria-hidden": "true",
      innerHTML: strokeWidth == 1.5 ? body : body.replace(/stroke-width="([\d.]+)"/g, (_, w) => `stroke-width="${(Number(w) * Number(strokeWidth)) / 1.5}"`),
    });
  C.props = ["size", "strokeWidth"];
  return C;
}
const DotsVertical = icon("<g fill=\"none\" stroke=\"currentColor\" stroke-width=\"1.5\" stroke-linecap=\"round\" stroke-linejoin=\"round\"><path d=\"M11 12a1 1 0 1 0 2 0a1 1 0 1 0 -2 0\" /><path d=\"M11 19a1 1 0 1 0 2 0a1 1 0 1 0 -2 0\" /><path d=\"M11 5a1 1 0 1 0 2 0a1 1 0 1 0 -2 0\" /></g>");
defineOptions({ name: "PeopleTable" });
</script>

<template>
  <div data-ingot-surface="" style="display:inline-block;vertical-align:top;background:#fefefe;border-radius:24px;box-shadow:inset 0 0 0 1.1px #eaeaea;padding:23px">
    <div style="width:1199.7px;height:749.5px;display:flex;flex-direction:column;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
      <div style="width:1201.9px;height:39.4px;flex-shrink:0;border-radius:8.8px;background:#fafafa;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Name</p>
        </div>
        <div style="width:132px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Status</p>
        </div>
        <div style="width:160px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Plan</p>
        </div>
        <div style="width:80px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Orders</p>
        </div>
        <div style="width:124px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Lifetime value</p>
        </div>
        <div style="width:150px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Engagement</p>
        </div>
        <div style="width:160px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">Last activity</p>
        </div>
        <div style="width:57.9px;height:39.4px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7d818c">{{ " " }}</p>
        </div>
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(253, 75, 35, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#fd4b23">OB</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Olivia Bennett</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">olivia.bennett@gmail.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Plus</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">12</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$1,284</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">64%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Today, 10:24 AM</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(77, 152, 254, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#4d98fe">MR</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Marcus Reid</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">marcus.reid@outlook.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Starter</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">5</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$486</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">48%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Yesterday, 6:12 PM</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(255, 114, 171, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#ff72ab">AK</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Aisha Khan</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">aisha.khan@icloud.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Studio</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">9</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$1,032</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">82%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 12, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(24, 177, 112, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">DP</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Daniel Park</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">dpark@fastmail.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#999999">—</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">2</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$148</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">36%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 9, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(124, 92, 255, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7c5cff">SM</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Sofia Moreno</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">sofia.moreno@gmail.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Plus</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">7</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$812</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">71%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 11, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(0, 68, 255, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#0044ff">LO</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Liam O'Connor</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">liam.oconnor@yahoo.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#f4f4f5;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#6c6c6c" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#6c6c6c">Unsubscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#999999">—</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">1</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$64</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">8%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Nov 30, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(253, 75, 35, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#fd4b23">HW</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Hannah Weiss</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">hannah.weiss@proton.me</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Starter</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">4</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$356</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">55%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 13, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(77, 152, 254, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#4d98fe">NF</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Noah Fischer</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">noah.fischer@web.de</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#fff1f1;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#e5484d" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#e5484d">Bounced</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#999999">—</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">0</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$0</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">0%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Oct 21, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(255, 114, 171, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#ff72ab">GL</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Grace Liu</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">grace.liu@gmail.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#999999">—</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">3</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$218</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">42%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 10, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(24, 177, 112, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">EB</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Ethan Brooks</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">ethan.brooks@hey.com</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Harbor Club Plus</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">10</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$1,146</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">60%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 13, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
      <div style="width:1201.9px;height:1.1px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
        <div style="flex:1 1 0;min-width:0;height:1.1px;flex-shrink:0;background:#eeeeee" />
      </div>
      <div style="width:1201.9px;height:63.6px;flex-shrink:0;border-radius:8.8px;display:flex;flex-direction:row;justify-content:flex-start;align-items:center;box-sizing:border-box">
        <div style="width:46px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="width:17.5px;height:17.5px;flex-shrink:0;border-radius:4.4px;background:#ffffff;box-shadow:inset 0 0 0 1.1px #d0d3d9;display:flex;flex-direction:row;padding:1.1px 1.1px 1.1px 1.1px;justify-content:center;align-items:center;box-sizing:border-box" />
        </div>
        <div style="width:292px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:11px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <div style="width:32.9px;height:32.9px;flex-shrink:0;border-radius:16.4px;background:rgba(124, 92, 255, 0.14);display:flex;flex-direction:row;justify-content:center;align-items:center;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#7c5cff">CM</p>
            </div>
            <div style="flex-shrink:0;display:flex;flex-direction:column;gap:2.2px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:500;color:#222222">Chloe Martin</p>
              <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:400;color:#999999">chloe.martin@outlook.co.uk</p>
            </div>
          </div>
        </div>
        <div style="width:132px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;border-radius:6.6px;background:#e8f7f0;display:flex;flex-direction:row;padding:3.3px 8.8px 3.3px 7.7px;gap:5.5px;justify-content:flex-start;align-items:center;box-sizing:border-box">
            <svg style="width:6.6px;height:6.6px;flex-shrink:0;display:block;line-height:0" xmlns="http://www.w3.org/2000/svg" width="6.57" height="6.57" viewBox="0 0 6.57 6.57" fill="none" overflow="visible">
              <path transform="matrix(1 0 0 1 0 0)" d="M6.57 3.285 C6.57 5.09926 5.09926 6.57 3.285 6.57 C1.47074 6.57 0 5.09926 0 3.285 C0 1.47074 1.47074 0 3.285 0 C5.09926 0 6.57 1.47074 6.57 3.285 Z" fill="#18b170" />
            </svg>
            <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:17px;font-family:'Geist';font-size:13.1px;font-weight:500;color:#18b170">Subscribed</p>
          </div>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#999999">—</p>
        </div>
        <div style="width:80px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">1</p>
        </div>
        <div style="width:124px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">$42</p>
        </div>
        <div style="width:150px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <div style="flex-shrink:0;display:flex;flex-direction:row;gap:2.4px;justify-content:flex-start;align-items:flex-start;box-sizing:border-box">
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:linear-gradient(180deg, #fd613d 0%, #fd4b23 100%)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
            <div style="width:2.9px;height:13.2px;flex-shrink:0;border-radius:1.4px;background:rgba(253, 75, 35, 0.16)" />
          </div>
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">29%</p>
        </div>
        <div style="width:160px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-start;align-items:center;box-sizing:border-box">
          <p style="flex-shrink:0;margin:0;text-align:left;white-space:pre;line-height:19px;font-family:'Geist';font-size:14.2px;font-weight:400;color:#2d2d2d">Dec 6, 2026</p>
        </div>
        <div style="width:57.9px;height:63.6px;flex-shrink:0;display:flex;flex-direction:row;padding:0px 13.1px 0px 13.1px;gap:8.8px;justify-content:flex-end;align-items:center;box-sizing:border-box">
          <DotsVertical :size="17.5" style="width:17.5px;height:17.5px;flex-shrink:0;color:#c4c4c4;display:block" />
        </div>
      </div>
    </div>
  </div>
</template>
