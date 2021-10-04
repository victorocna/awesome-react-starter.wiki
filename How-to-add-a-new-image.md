To include any image in any of your React components:

1. add your **optimized** image in the `public` folder
2. make sure your image is **optimized for quality and for resolution**
3. use the image in any React component without importing it

Example of a profile component with a custom image saved in the `public/images` folder with the `profile.jpg` name:

```jsx
const Profile = ({ name }) => {
  return (
    <div>
      <img src="/images/profile.jpg" alt="Profile image" />
      <p>{name}</p>
    </div>
  );
};

```

Image optimizations:

- optimize for quality: compress the image with [lossless algorithms](https://en.wikipedia.org/wiki/Lossless_compression) without reducing its quality
- optimize for resolution: reduce the width and height of the image when needed