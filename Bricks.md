Bricks are the barebones of our components.

## Author
Props: 
- author: String.

```
export default function Author({ author }) {
  return (
    <div className={styles.author}>
      <YOUR_LOGO_ICON />
      <p>{author}</p>
    </div>
  );
}
```
## Button
Props:
- slug: String.
- name: String.
- mode: String.

```
export default function Button(props) {
  const { slug, name, mode } = props;
  return (
    <div
      className={cx(
        styles.button,
        mode === 'primary' && styles.primary,
        mode === 'secondary' && styles.secondary,
      )}
    >
      <Link to={slug}>{name}</Link>
      {mode === 'secondary' && <ArrowRightICO />}
    </div>
  );
}
```
