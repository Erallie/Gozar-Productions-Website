<script lang="ts">
	import Button from "./Button.svelte";
	import Section from "./Section.svelte";
	import { SectionType, TextColor } from "$lib/types/types";
	import NotificationButton from "./NotificationButton.svelte";
	/* import Donate from "./Donate.svelte"; */

	const title = "Gozar Productions";
	const description =
		"Gozar Productions is a small company engaging in projects ranging from short films and music videos to Discord bots and Obsidian plugins to live music performances in virtual reality. Birthed from a young girl's aspirations and pet projects, this small company endeavors to share our passions with the world for all to enjoy.";
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta property="og:title" content="{title}: A Musical Film Company" />
	<meta property="og:description" content={description} />
	<meta
		property="og:image"
		content="https://gozarproductions.com/website-preview-new.jpg"
	/>
	<meta property="og:image:width" content="1920" />
	<meta property="og:image:height" content="960" />
	<meta property="og:image:type" content="image/jpeg" />
	<meta property="og:url" content="https://gozarproductions.com" />
	<meta property="og:site_name" content={title} />
	<meta property="og:type" content="website" />

	<meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:site" content="@ErikaGozar" />
    <meta name="twitter:creator" content="@ErikaGozar" />
	<meta name="twitter:title" content="{title}: A Musical Film Company" />
	<meta name="twitter:description" content={description} />
	<meta
		name="twitter:image"
		content="https://gozarproductions.com/website-preview-new.webp"
	/>

	<link rel="canonical" href="https://gozarproductions.com/" />
</svelte:head>

<Section id="about" type={SectionType.First} textColor={TextColor.Black}>
	<h2>Who we are</h2>
	<p>
		Gozar Productions is a small company engaging in projects ranging from
		short films and music videos to Discord bots and Obsidian plugins to
		live music performances in virtual reality. Birthed from a young girl's
		aspirations and pet projects, this small company endeavors to share our
		passions with the world for all to enjoy.
	</p>
</Section>

<Section
	id="videos"
	type={SectionType.Video}
	backgroundSource="/watch-background.webm"
	backgroundVideoMp4="/watch-background.mp4"
	textColor={TextColor.White}
>
	<h2>Our Videos</h2>
	<p>
		Whether we're filming covers of Disney and musical theater favorites, or
		sharing lyric videos of new original songs, or even producing fan short
		films based on our favorite series, you can find all of our videos on
		our YouTube channel.
	</p>
	<Button link="https://youtube.com/GozarProductions" newTab={true}>
		Watch us now
	</Button>
</Section>

<Section
	id="music"
	type={SectionType.Image}
	backgroundSource="/music-background-lighter-35.webp"
	textColor={TextColor.Black}
>
	<h2>Our music</h2>
	<p>
		The genius behind our original music is the mind of a brilliant woman
		named Erika Gozar. She writes all of our original scores with simply an
		ear for music and no formal training in composition.
	</p>
	<Button link="https://music.gozarproductions.com" newTab={false}>
		Listen now
	</Button>
</Section>

<Section
	id="code"
	type={SectionType.Image}
	textColor={TextColor.White}
	backgroundSource="/code-background.webp"
>
	<h2>Our code</h2>
	<p>
		Along with our musical and cinematic endeavors, we also create a number
		of code-based tools, ranging from Discord bots and Obsidian plugins to
		VR aids. We aim to make our projects free for all to use.
	</p>
	<Button link="https://github.com/Erallie" newTab={true}
		>View our projects</Button
	>
</Section>

<Section
	id="streams"
	type={SectionType.Image}
	textColor={TextColor.White}
	backgroundSource="/twitch-background-3.webp"
>
	<h2>Our Streams</h2>
	<p>
		We also have streams on Twitch, YouTube, and TikTok, where we're either
		singing, playing video games, writing and voice acting, or just chatting
		with you guys! If you wanna get a chance to meet the team, join us
		during our streams!
	</p>

	<div class="columns horizontal-container">
		<Button link="https://twitch.tv/Erallie" newTab={true} columns={true}
			>Visit Twitch</Button
		>
		<Button
			link="https://www.youtube.com/@ErallieVODs"
			newTab={true}
			columns={true}>Visit YouTube</Button
		>
		<Button
			link="https://www.tiktok.com/@erallievods"
			newTab={true}
			columns={true}>Visit TikTok</Button
		>
	</div>
</Section>

<Section id="songlist" type={SectionType.White} textColor={TextColor.Black}>
	<h2>Our Songlist</h2>
	<p>
		During our Singing Streams, we choose to sing <em>only</em> your song requests.
		We have a website where you can view our available songs, request a song,
		and watch the request queue. Our Singing Streams only last an hour, so make
		sure you get those requests in quickly!
	</p>

	<Button link="https://songlist.gozarproductions.com">View Songlist</Button>
</Section>

<Section
	id="vcc"
	type={SectionType.Image}
	textColor={TextColor.White}
	backgroundSource="/vcc-background-6.webp"
>
	<h2>Our VCC Packages</h2>
	<p>
		We create world and avatar tools and packages for <a
			href="https://hello.vrchat.com/"
			target="_blank"
			class="light-override">VRChat</a
		>
		and offer them for <em>free</em> via our listing for the VRChat Creator Companion.
		Our heart is to share these tools with as many people as possible to enhance
		their virtual experience, and the VCC is the best way to do that.
	</p>
	<Button link="https://vcc.gozarproductions.com" newTab={true}
		>View Packages</Button
	>
</Section>

<Section
	id="assets"
	type={SectionType.Video}
	textColor={TextColor.White}
	backgroundSource="/vr-assets-background-2.webm"
	backgroundVideoMp4="/vr-assets-background-2.mp4"
>
	<h2>Our VR Assets</h2>
	<p>
		We just recently started selling assets for VR games like <a
			href="https://hello.vrchat.com/"
			target="_blank"
			class="light-override">VRChat</a
		>. While our collection is still small, we offer unique items that can
		add a bit of magic to your VR gaming experience.
	</p>
	<div class="columns horizontal-container">
		<Button link="https://erallie.booth.pm/" newTab={true} columns={true}
			>Visit Booth</Button
		>
		<Button link="https://erallie.gumroad.com/" newTab={true} columns={true}
			>Visit Gumroad</Button
		>
		<Button link="https://jinxxy.com/Erallie" newTab={true} columns={true}
			>Visit Jinxxy</Button
		>
	</div>
</Section>

<Section
	id="disney"
	type={SectionType.Image}
	textColor={TextColor.White}
	backgroundSource="/disney-ball-background-4.webp"
>
	<h2>Our Disney Balls</h2>
	<p>
		Unaffiliated with Gozar Productions or The Walt Disney Company, we throw
		Disney-themed balls in the metaverse through <a
			href="https://hello.vrchat.com/"
			target="_blank"
			class="light-override">VRChat</a
		>. With beautiful music, breathtaking performances, and a new King and
		Queen announced each time, each event is a night you won't want to miss!
	</p>
	<Button link="https://disney.gozarproductions.com" newTab={false}
		>Learn More</Button
	>
</Section>

<Section
	id="merch"
	type={SectionType.Image}
	textColor={TextColor.Black}
	backgroundSource="/shop-background.webp"
>
	<h2>Our Merch</h2>
	<p>
		We offer merchandise and high-quality downloads through our online
		store. All proceeds directly support the creation of bigger and better
		projects.
	</p>
	<Button link="https://ko-fi.com/gozarproductions/shop/merch" newTab={true}
		>Browse Shop</Button
	>
</Section>

<Section id="get-notified" type={SectionType.White} textColor={TextColor.Black}>
	<h2>Get Notified</h2>
	<p>
		We share frequent updates on our current projects and seek active input
		from our Discord community. Join our server to be the first to know
		about our latest works or to get involved in the things we do.
	</p>

	<div class="columns notified">
		<div>
			<Button
				link="https://discord.gozarproductions.com/"
				newTab={true}
				customSVG
				columns={true}
			>
				Join our Discord
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="127.14px"
					height="96.36px"
					viewBox="0 0 127.14 96.36"
				>
					<path
						fill="currentColor"
						d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.23,46,96.12,53,91.08,65.69,84.69,65.69Z"
					/>
				</svg>
			</Button>
		</div>
		<span class="or">- or -</span>
		<div>
			Follow us on social media:
			<div class="notification-grid">
				<NotificationButton
					link="https://facebook.com/GozarProductions"
					newTab={true}
					><svg
						version="1.0"
						xmlns="http://www.w3.org/2000/svg"
						width="2143.000000pt"
						height="2143.000000pt"
						viewBox="0 0 2143.000000 2143.000000"
						preserveAspectRatio="xMidYMid meet"
					>
						<metadata>
							Created by potrace 1.16, written by Peter Selinger
							2001-2019
						</metadata>
						<g
							transform="translate(0.000000,2143.000000) scale(0.100000,-0.100000)"
							fill="currentColor"
							stroke="none"
						>
							<path
								d="M10115 21369 c-1118 -64 -2202 -296 -3245 -697 -416 -160 -990 -430
-1375 -648 -1717 -970 -3119 -2372 -4089 -4089 -140 -247 -391 -755 -501
-1015 -498 -1170 -773 -2354 -845 -3635 -13 -236 -13 -915 0 -1152 99 -1754
605 -3410 1498 -4903 217 -363 559 -855 816 -1175 1638 -2040 3919 -3397 6471
-3850 109 -19 199 -35 201 -35 2 0 4 1679 4 3730 l0 3730 -1355 0 -1355 0 0
1545 0 1545 1355 0 1354 0 4 1393 c4 1479 3 1446 53 1792 183 1273 792 2233
1769 2787 449 255 1011 426 1615 493 613 67 1625 16 2693 -135 154 -22 281
-40 283 -40 2 0 4 -591 4 -1314 l0 -1315 -797 -4 c-853 -4 -892 -6 -1118 -59
-583 -135 -971 -513 -1109 -1078 -55 -228 -56 -248 -56 -1431 l0 -1089 1475 0
c1331 0 1475 -2 1475 -16 0 -16 -456 -3001 -466 -3047 l-6 -27 -1239 0 -1239
0 -2 -3730 -3 -3730 25 5 c14 2 81 14 149 25 861 144 1812 441 2637 823 825
383 1635 893 2324 1466 491 408 1013 930 1421 1421 1286 1547 2115 3461 2363
5460 61 490 80 811 80 1345 0 535 -19 855 -80 1345 -320 2575 -1591 4962
-3558 6685 -562 492 -1219 954 -1871 1315 -229 127 -695 355 -935 457 -1170
501 -2363 780 -3639 853 -209 11 -975 11 -1186 -1z"
							/>
						</g>
					</svg>
				</NotificationButton>
				<NotificationButton
					link="https://x.com/ErikaGozar"
					newTab={true}
					columns={true}
					><svg
						width="1200"
						height="1227"
						viewBox="0 0 1200 1227"
						fill="none"
						xmlns="http://www.w3.org/2000/svg"
					>
						<path
							d="M714.163 519.284L1160.89 0H1055.03L667.137 450.887L357.328 0H0L468.492 681.821L0 1226.37H105.866L515.491 750.218L842.672 1226.37H1200L714.137 519.284H714.163ZM569.165 687.828L521.697 619.934L144.011 79.6944H306.615L611.412 515.685L658.88 583.579L1055.08 1150.3H892.476L569.165 687.854V687.828Z"
							fill="currentColor"
						/>
					</svg>
				</NotificationButton>

				<NotificationButton
					link="https://bsky.app/profile/gozarproductions.bsky.social"
					newTab={true}
					columns={true}
					><svg
						width="568"
						height="501"
						viewBox="0 0 568 501"
						fill="none"
						xmlns="http://www.w3.org/2000/svg"
					>
						<path
							d="M123.121 33.6637C188.241 82.5526 258.281 181.681 284 234.873C309.719 181.681 379.759 82.5526 444.879 33.6637C491.866 -1.61183 568 -28.9064 568 57.9464C568 75.2916 558.055 203.659 552.222 224.501C531.947 296.954 458.067 315.434 392.347 304.249C507.222 323.8 536.444 388.56 473.333 453.32C353.473 576.312 301.061 422.461 287.631 383.039C285.169 375.812 284.017 372.431 284 375.306C283.983 372.431 282.831 375.812 280.369 383.039C266.939 422.461 214.527 576.312 94.6667 453.32C31.5556 388.56 60.7778 323.8 175.653 304.249C109.933 315.434 36.0535 296.954 15.7778 224.501C9.94525 203.659 0 75.2916 0 57.9464C0 -28.9064 76.1345 -1.61183 123.121 33.6637Z"
							fill="currentColor"
						/>
					</svg>
				</NotificationButton>
				<NotificationButton
					link="https://www.instagram.com/gozarproductions/"
					newTab={true}
					columns={true}
					><svg
						id="Layer_1"
						data-name="Layer 1"
						xmlns="http://www.w3.org/2000/svg"
						viewBox="0 0 1000 1000"
						><defs
							><style>
								.cls-1 {
									fill: currentColor;
								}
							</style></defs
						><path
							class="cls-1"
							d="M295.42,6c-53.2,2.51-89.53,11-121.29,23.48-32.87,12.81-60.73,30-88.45,57.82S40.89,143,28.17,175.92c-12.31,31.83-20.65,68.19-23,121.42S2.3,367.68,2.56,503.46,3.42,656.26,6,709.6c2.54,53.19,11,89.51,23.48,121.28,12.83,32.87,30,60.72,57.83,88.45S143,964.09,176,976.83c31.8,12.29,68.17,20.67,121.39,23s70.35,2.87,206.09,2.61,152.83-.86,206.16-3.39S799.1,988,830.88,975.58c32.87-12.86,60.74-30,88.45-57.84S964.1,862,976.81,829.06c12.32-31.8,20.69-68.17,23-121.35,2.33-53.37,2.88-70.41,2.62-206.17s-.87-152.78-3.4-206.1-11-89.53-23.47-121.32c-12.85-32.87-30-60.7-57.82-88.45S862,40.87,829.07,28.19c-31.82-12.31-68.17-20.7-121.39-23S637.33,2.3,501.54,2.56,348.75,3.4,295.42,6m5.84,903.88c-48.75-2.12-75.22-10.22-92.86-17-23.36-9-40-19.88-57.58-37.29s-28.38-34.11-37.5-57.42c-6.85-17.64-15.1-44.08-17.38-92.83-2.48-52.69-3-68.51-3.29-202s.22-149.29,2.53-202c2.08-48.71,10.23-75.21,17-92.84,9-23.39,19.84-40,37.29-57.57s34.1-28.39,57.43-37.51c17.62-6.88,44.06-15.06,92.79-17.38,52.73-2.5,68.53-3,202-3.29s149.31.21,202.06,2.53c48.71,2.12,75.22,10.19,92.83,17,23.37,9,40,19.81,57.57,37.29s28.4,34.07,37.52,57.45c6.89,17.57,15.07,44,17.37,92.76,2.51,52.73,3.08,68.54,3.32,202s-.23,149.31-2.54,202c-2.13,48.75-10.21,75.23-17,92.89-9,23.35-19.85,40-37.31,57.56s-34.09,28.38-57.43,37.5c-17.6,6.87-44.07,15.07-92.76,17.39-52.73,2.48-68.53,3-202.05,3.29s-149.27-.25-202-2.53m407.6-674.61a60,60,0,1,0,59.88-60.1,60,60,0,0,0-59.88,60.1M245.77,503c.28,141.8,115.44,256.49,257.21,256.22S759.52,643.8,759.25,502,643.79,245.48,502,245.76,245.5,361.22,245.77,503m90.06-.18a166.67,166.67,0,1,1,167,166.34,166.65,166.65,0,0,1-167-166.34"
							transform="translate(-2.5 -2.5)"
						/></svg
					>
				</NotificationButton>
				<NotificationButton
					link="https://www.youtube.com/@GozarProductions/posts"
					newTab={true}
					columns={true}
					><svg xmlns="http://www.w3.org/2000/svg" viewBox="201 116 781.5 781.5" width="781.5" height="781.5">
                    <path d="M521.69 234.19C531.58 232.28 543.42 234 553.5 234C575.5 234 597.5 234 619.5 234C658.51 234 701.07 233.51 739.5 237C746.11 237.6 752.89 236.4 759.5 237C779.32 238.8 799.9 237.89 819.53 240.97C827.07 242.15 834.93 240.85 842.47 242.03C873.06 246.82 903.62 247.3 929.97 266.53C964.23 291.53 968.05 332.3 974.03 370.47C976.57 386.66 976.43 403.33 978.97 419.53C979.95 425.77 979 432.33 979.97 438.53C980.94 444.71 979.06 451.29 980.03 457.47C982.53 473.39 982.47 502.36 981 518.5C979.98 529.74 982.02 541.26 981 552.5C978.55 579.42 979.2 606.9 975.03 633.53C968.89 672.77 968.09 719.11 931.97 745.47C893.4 773.61 857.18 767.12 813.47 773.97C802.29 775.72 790.62 774.22 779.47 775.97C772.65 777.04 765.37 775.38 758.5 776C736.29 778.02 712.84 779 690.5 779C676.37 779 661.57 777.72 647.5 779C629.13 780.67 610.14 780 591.5 780C572.86 780 553.87 780.67 535.5 779C521.43 777.72 506.63 779 492.5 779C470.18 779 446.7 778.02 424.5 776C417.63 775.38 410.35 777.04 403.53 775.97C392.38 774.22 380.71 775.72 369.53 773.97C360.99 772.63 352.1 773.31 343.53 771.97C318.62 768.07 294.9 766.85 271 757.5C262.06 754 254.61 747 247.03 741.47C243.76 739.08 241.44 735.57 239 732.5C216.55 704.24 214.39 679.69 209.03 645.47C208.16 639.88 208.84 634.12 207.97 628.53C204.67 607.46 206.33 585.55 203.03 564.47C201.76 556.34 204.24 547.66 202.97 539.53C199.67 518.48 201.08 493.65 203 472.5C203.69 464.9 202.31 457.1 203 449.5C204.93 428.27 204.68 406.49 207.97 385.47C208.84 379.88 208.16 374.12 209.03 368.53C215.65 326.29 220.36 290.44 258.03 263.53C276.51 250.33 300.11 247.39 321.53 244.03C327.12 243.16 332.88 243.84 338.47 242.97C359.54 239.67 381.45 241.33 402.53 238.03C409.09 237 416 238.05 422.53 237.03C430.72 235.75 439.37 237.31 447.53 236.03C457.67 234.44 468.42 236.61 478.53 235.03C492.64 232.82 507.69 236.88 521.69 234.19ZM514.01 391C514.01 468.33 514.01 545.67 514.01 623C581 584.17 648 545.33 715 506.5C648 468 581 429.5 514.01 391Z" fill="currentColor" fill-rule="evenodd" stroke="currentColor" stroke-width="0.25" stroke-linejoin="round"/>
                    </svg>
				</NotificationButton>
				<NotificationButton
					link="https://ko-fi.com/GozarProductions"
					newTab={true}
					columns={true}
					><svg
						width="241"
						height="194"
						viewBox="0 0 241 194"
						fill="none"
						xmlns="http://www.w3.org/2000/svg"
					>
						<mask
							id="mask0_1_219"
							style="mask-type:luminance"
							maskUnits="userSpaceOnUse"
							x="-1"
							y="0"
							width="242"
							height="194"
						>
							<path
								d="M240.469 0.958984H-0.00585938V193.918H240.469V0.958984Z"
								fill="white"
							/>
						</mask>
						<g mask="url(#mask0_1_219)">
							<path
								d="M96.1344 193.911C61.1312 193.911 32.6597 178.256 15.9721 149.829C1.19788 124.912 -0.00585938 97.9229 -0.00585938 67.7662C-0.00585938 49.8876 5.37293 34.3215 15.5413 22.7466C24.8861 12.1157 38.1271 5.22907 52.8317 3.35378C70.2858 1.14271 91.9848 0.958984 114.545 0.958984C151.259 0.958984 161.63 1.4088 176.075 2.85328C195.29 4.76026 211.458 11.932 222.824 23.5955C234.368 35.4428 240.469 51.2624 240.469 69.3627V72.9994C240.469 103.885 219.821 129.733 191.046 136.759C188.898 141.827 186.237 146.871 183.089 151.837L183.006 151.964C172.869 167.632 149.042 193.918 103.401 193.918H96.1281L96.1344 193.911Z"
								fill="white"
							/>
							<path
								d="M174.568 17.9772C160.927 16.6151 151.38 16.1589 114.552 16.1589C90.908 16.1589 70.9008 16.387 54.7644 18.4334C33.3949 21.164 15.2058 37.5285 15.2058 67.7674C15.2058 98.0066 16.796 121.422 29.0741 142.107C42.9425 165.751 66.1302 178.707 96.1412 178.707H103.414C140.242 178.707 160.25 159.156 170.253 143.698C174.574 136.874 177.754 130.058 179.801 123.234C205.947 120.96 225.27 99.3624 225.27 72.9941V69.3577C225.27 40.9432 206.631 21.164 174.574 17.9772H174.568Z"
								fill="white"
							/>
							<path
								d="M15.1975 67.7674C15.1975 37.5285 33.3866 21.164 54.7559 18.4334C70.8987 16.387 90.906 16.1589 114.544 16.1589C151.372 16.1589 160.919 16.6151 174.559 17.9772C206.617 21.1576 225.255 40.937 225.255 69.3577V72.9941C225.255 99.3687 205.932 120.966 179.786 123.234C177.74 130.058 174.559 136.874 170.238 143.698C160.235 159.156 140.228 178.707 103.4 178.707H96.1264C66.1155 178.707 42.9277 165.751 29.0595 142.107C16.7814 121.422 15.1912 98.4563 15.1912 67.7674"
								fill="#202020"
							/>
							<path
								d="M32.2469 67.9899C32.2469 97.3168 34.0654 116.184 43.6127 133.689C54.5225 153.924 74.3018 161.653 96.8117 161.653H103.857C133.411 161.653 147.736 147.329 155.693 134.829C159.558 128.462 162.966 121.417 164.784 112.547L166.147 106.864H174.332C192.521 106.864 208.208 92.09 208.208 73.2166V69.8082C208.208 48.6669 195.024 37.5228 172.058 34.7987C159.102 33.6646 151.372 33.2084 114.538 33.2084C89.7602 33.2084 72.0272 33.4364 58.6152 35.4828C39.7483 38.2134 32.2407 48.8951 32.2407 67.9899"
								fill="white"
							/>
							<path
								d="M166.158 83.6801C166.158 86.4107 168.204 88.4572 171.841 88.4572C183.435 88.4572 189.802 81.8619 189.802 70.9523C189.802 60.0427 183.435 53.2195 171.841 53.2195C168.204 53.2195 166.158 55.2657 166.158 57.9963V83.6866V83.6801Z"
								fill="#202020"
							/>
							<path
								d="M54.5321 82.3198C54.5321 95.732 62.0332 107.326 71.5807 116.424C77.9478 122.562 87.9515 128.93 94.7685 133.022C96.8147 134.157 98.8611 134.841 101.136 134.841C103.866 134.841 106.134 134.157 107.959 133.022C114.782 128.93 124.779 122.562 130.919 116.424C140.694 107.332 148.195 95.7383 148.195 82.3198C148.195 67.7673 137.286 54.8115 121.599 54.8115C112.28 54.8115 105.912 59.5882 101.136 66.1772C96.8147 59.582 90.2259 54.8115 80.9001 54.8115C64.9855 54.8115 54.5256 67.7673 54.5256 82.3198"
								fill="#FF5A16"
							/>
						</g>
					</svg>
				</NotificationButton>
				<NotificationButton
					link="https://vrc.group/GOZAR.6930"
					newTab={true}
					columns={true}
					><svg
						id="Logo"
						xmlns="http://www.w3.org/2000/svg"
						viewBox="150 100 900 400"
					>
						<path
							fill="currentColor"
							d="M982.78,113.33H217.23c-24.93,0-45.23,20.29-45.23,45.23v188.9c0,24.95,20.3,45.23,45.23,45.23h663.19l61.54,79.17c7.64,9.82,15.79,14.79,24.25,14.79,5.46,0,10.55-2.11,14.38-5.94,4.56-4.59,6.87-11,6.86-19.11l-.08-69.16c22.78-2.31,40.64-21.6,40.64-45v-188.89c0-24.96-20.29-45.23-45.22-45.23ZM1011.34,347.47c0,15.78-12.8,28.56-28.56,28.56h-12.1v1.11l.12,84.57c-.02,5.53-1.76,8.29-4.59,8.29s-6.76-2.8-11.1-8.37l-66.52-85.61H217.23c-15.79,0-28.56-12.78-28.56-28.56v-187.81c0-15.78,12.78-28.56,28.56-28.56h765.55c15.78,0,28.56,12.8,28.56,28.56v187.81Z"
						/>
						<path
							fill="currentColor"
							d="M330.47,177.77c-4.53,0-8.02,1.45-9.06,5.36l-31.29,111.56-31.5-111.56c-1.04-3.92-4.53-5.36-9.06-5.36-7.19,0-16.87,4.53-16.87,11.12,0,.41.21,1.23.41,2.06l39.73,129.48c2.06,6.17,9.47,9.06,17.29,9.06s15.44-2.89,17.29-9.06l39.52-129.48c.21-.83.41-1.43.41-2.06,0-6.38-9.66-11.12-16.87-11.12Z"
						/>
						<path
							fill="currentColor"
							d="M434.81,261.96c15.44-4.74,26.97-17.5,26.97-41.16,0-32.75-21.82-43.03-48.79-43.03h-40.75c-5.15,0-8.64,3.91-8.64,8.23h-.02v133.83c0,5.55,6.59,8.44,13.38,8.44s13.38-2.89,13.38-8.44v-53.73h17.29l29.24,56.81c2.06,4.11,5.57,6.38,9.27,6.38,7.81,0,16.67-7.21,16.67-14,0-.83-.19-2.26-1.02-3.3l-26.97-50.02ZM413.01,245.07h-22.65v-43.84h22.65c13.38,0,22.03,5.76,22.03,22.03s-8.64,21.82-22.03,21.82Z"
						/>
						<polygon
							fill="currentColor"
							points="771.7 274.52 807.52 274.52 789.61 211.33 771.7 274.52"
						/>
						<path
							fill="currentColor"
							d="M938.76,164.13h-432.7c-15.78,0-28.56,12.79-28.56,28.56v120.64c0,15.78,12.79,28.56,28.56,28.56h432.7c15.78,0,28.56-12.79,28.56-28.56v-120.64c0-15.78-12.79-28.56-28.56-28.56ZM548.36,305.98v.03c18.72,0,20.38-13.38,20.99-22.03.41-6.38,6.17-8.44,13.17-8.44,9.27,0,13.59,2.68,13.59,13.17,0,24.91-20.38,40.75-49.2,40.75-25.93,0-47.34-12.76-47.34-47.15v-57.43c0-34.37,21.61-47.15,47.54-47.15,28.61,0,49,15.23,49,39.11,0,10.7-4.32,13.17-13.38,13.17-7.62,0-13.17-2.26-13.38-8.44-.41-6.38-1.85-20.38-21.4-20.38-13.8,0-21.61,7.62-21.61,23.67v57.43c0,16.06,7.81,23.67,22.03,23.67ZM716.11,319.8v.02c0,5.55-6.79,8.44-13.38,8.44s-13.38-2.89-13.38-8.44v-59.08h-46.32v59.08c0,5.55-6.79,8.44-13.38,8.44s-13.38-2.89-13.38-8.44v-133.82c0-5.76,6.59-8.23,13.38-8.23s13.38,2.47,13.38,8.23v53.73h46.32v-53.73c0-5.76,6.59-8.23,13.38-8.23s13.38,2.47,13.38,8.23v133.8ZM830.15,328.25h0c-4.53,0-8.02-1.43-9.06-5.36l-7.83-27.39h-47.15l-7.81,27.39c-1.04,3.91-4.53,5.36-9.06,5.36-7.21,0-16.87-4.53-16.87-11.12,0-.41.21-1.23.41-2.06l39.73-129.48c1.85-6.17,9.47-9.06,17.08-9.06s15.44,2.89,17.29,9.06l39.73,129.48c.21.83.41,1.43.41,2.06,0,6.38-9.68,11.12-16.87,11.12ZM936.77,201.85h-30.05v117.94c0,5.55-6.79,8.44-13.38,8.44s-13.38-2.89-13.38-8.44v-117.94h-30.26c-5.34,0-8.44-5.57-8.44-12.14,0-5.76,2.68-11.95,8.44-11.95h87.07c5.76,0,8.44,6.17,8.44,11.95,0,6.38-3.09,12.14-8.44,12.14Z"
						/>
					</svg>
				</NotificationButton>
			</div>
		</div>
	</div>
</Section>

<Section
	id="donate"
	type={SectionType.Image}
	textColor={TextColor.White}
	backgroundSource="/donate-background.webp"
>
	<h2>Donate</h2>
	<p>
		Being a small company, we don't really make any money. So it's difficult
		to provide for the resources necessary to make great videos. If you
		pitch in even just a dollar or two, it could help us reach great
		heights.
	</p>
	<Button link="https://ko-fi.com/gozarproductions" newTab={true}
		>Donate</Button
	>
	<!-- <Donate /> -->
</Section>

<Section id="contact" type={SectionType.White} textColor={TextColor.Black}>
	<h2>Contact us</h2>
	<p>We're always here to answer your questions!</p>

	<div class="columns">
		<div>
			<h3>Gozar Productions</h3>
			<hr />
			<a href="mailto:contact@gozarproductions.com"
				>contact@gozarproductions.com</a
			>
		</div>
		<span class="or">- or -</span>
		<div>
			<Button
				link="https://discord.gozarproductions.com/"
				newTab={true}
				customSVG
				marginTopMultiplier={0}
				marginBottomMultiplier={0.5}
			>
				Join our Discord
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="127.14px"
					height="96.36px"
					viewBox="0 0 127.14 96.36"
				>
					<path
						fill="currentColor"
						d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.23,46,96.12,53,91.08,65.69,84.69,65.69Z"
					/>
				</svg>
			</Button>
			<br />
			<Button
				link="mailto:contact@gozarproductions.com"
				newTab={false}
				customSVG
				marginTopMultiplier={0.5}
				marginBottomMultiplier={0}
			>
				Send an email
				<svg
					width="20px"
					height="14px"
					viewBox="2 5 20 14"
					fill="none"
					xmlns="http://www.w3.org/2000/svg"
				>
					<g id="SVGRepo_bgCarrier" stroke-width="0" />
					<g
						id="SVGRepo_tracerCarrier"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
					<g id="SVGRepo_iconCarrier">
						<path
							fill-rule="evenodd"
							clip-rule="evenodd"
							d="M2.272 6.365C2 6.9 2 7.6 2 9v6c0 1.4 0 2.1.272 2.635a2.5 2.5 0 0 0 1.093 1.092C3.9 19 4.6 19 6 19h12c1.4 0 2.1 0 2.635-.273a2.5 2.5 0 0 0 1.092-1.092C22 17.1 22 16.4 22 15V9c0-1.4 0-2.1-.273-2.635a2.5 2.5 0 0 0-1.092-1.093C20.1 5 19.4 5 18 5H6c-1.4 0-2.1 0-2.635.272a2.5 2.5 0 0 0-1.093 1.093zM4.647 7h14.706a.5.5 0 0 1 .278.916l-7.075 4.732a1 1 0 0 1-1.112 0L4.369 7.916A.5.5 0 0 1 4.647 7z"
							fill="currentColor"
						/>
					</g>
				</svg>
			</Button>
		</div>
	</div>
</Section>

<style>
	div.horizontal-container {
		width: 40rem;
		max-width: 90dvw;
		margin-left: 50%;
		transform: translateX(-50%);
		flex-wrap: wrap;
	}
	/* div.two-horizontal-buttons {
		width: 46rem;
		max-width: 90dvw;

		position: relative;
		left: 50%;
		transform: translateX(-50%);

		display: flex;
		flex-direction: row;
		justify-content: center;
		flex-wrap: wrap;
	} */
	div.notification-grid {
		display: flex;
		flex-direction: row;
		justify-content: center;
		flex-wrap: wrap;
	}
	div.columns {
		display: flex;
		padding: 10px 0px;
		&.notified {
			/* width: min(90dvw, 840px);
			margin-left: 50%;
			transform: translateX(-50%); */
			flex-direction: column;
		}
		& > * {
			padding: 10px 0px;
			flex-grow: 1;
		}
		&:not(.notified) > :first-child {
			margin: auto 20px;
		}
		& > :last-child:not(.two-horizontal-buttons) {
			margin: auto 0px;
		}
		& > .or {
			white-space: nowrap;
			text-transform: uppercase;
			flex-grow: 0;
			flex-shrink: 0;
			margin: auto;
		}
		& h3 {
			margin-top: 0px;
			margin-bottom: 0.5em;
			font-weight: 700;
		}
	}

	hr {
		border-top: 1px solid black;
		width: 50%;
	}
	@media (max-width: 809px) {
		.columns {
			flex-direction: column;
		}
	}
</style>
