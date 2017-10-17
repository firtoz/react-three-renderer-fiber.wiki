## Define properties

TODO

e.g.

```ts
interface IPointLightProps {
  color?: number | string;
  intensity?: number;
  distance?: number;
  decay?: number;
}
```

## Define IntrinsicElements

TODO

e.g.

```ts
declare global {
  namespace JSX {
    interface IntrinsicElements {
      pointLight: IThreeElementPropsBase<PointLight> & IPointLightProps;
    }
  }
}
```

## Create descriptor class

TODO

e.g. 

```ts
class PointLightDescriptor extends Object3DDescriptorBase<IPointLightProps,
  PointLight> {

  constructor() {
    super();

    this.hasProp("color", (instance: PointLight,
                           newValue: number | string): void => {
      instance.color.set(newValue as any);
    }, false);
  }

  public createInstance(props: IPointLightProps) {
    return new THREE.PointLight(props.color, props.intensity, props.distance, props.decay);
  }
}
```
### Define props

TODO

### CreateInstance

TODO

## Export

```ts
export default new PointLightDescriptor();
```
