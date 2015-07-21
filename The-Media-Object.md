
# Media


	media: {

		// flyp database id
		id: 1,

		// link, text, image, video, audio, slideshow, binary, poll
		// currently, only image and audio are used (poll?)
		type: "video",

		// default: http
		service: "youtube",

		// the service-specific unique identifier
		key: "fZ9WiuJPnNA",

		// not yet active, declared in api v2
		title: "title for this media object",

		// not yet active, declared in api v2
		description: "description for this media object",

		// the web-page that represents this media object
		page: {
			url: "https://www.youtube.com/watch?v=fZ9WiuJPnNA"
		},

		// the image that represents this media object, the poster image for videos etc.
		image: {
			url: "https://i.ytimg.com/vi/fZ9WiuJPnNA/maxresdefault.jpg",
			width: 1280,
			height: 720,
			center: {
				x: 192,
				y: 339
			},
			detail: {
				x: 0,
				y: 0,
				width: 1280,
				height: 720
			}
			zoom: false
		},

		// the audio or video that represents this media object
		av: {

			// the url of the video itself (e.g. .mp4). 
			// youtube does not give access to the video files, so this url is null
			url: null,

			// url for an embeddable player
			playerurl: "https://www.youtube.com/embed/fZ9WiuJPnNA",

			// preferred width of this video
			width: 1280,

			// preferred height of this video
			height: 720,

			// duration in seconds if known
			duration: 90.25

			// also: in, out, autoplay, loop, volume, controls
			// not yet in use.

		}
	}

