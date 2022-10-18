Bricks are the barebones of our components.

## Author
Props: `author` String.

```
export default function Author({ author }) {
  return (
    <div className={styles.author}>
      <SkullICO />
      <p>{author}</p>
    </div>
  );
}
```