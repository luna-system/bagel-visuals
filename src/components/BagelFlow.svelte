<script lang="ts">
    import { onMount } from "svelte";
    import * as THREE from "three";

    let canvasContainer: HTMLDivElement;
    let morphValue = $state(0);
    let currentStateTitle = $state("Schwarzschild Black Hole");
    let currentStateDescription = $state(
        "Spherical event horizon with point singularity at center. No rotation. Classical general relativity solution.",
    );

    const states = [
        {
            range: [0, 33],
            title: "Schwarzschild Black Hole",
            description:
                "Spherical event horizon with point singularity at center. No rotation. Classical general relativity solution.",
        },
        {
            range: [34, 66],
            title: "Kerr Black Hole",
            description:
                "Oblate spheroid with ring singularity forming. Rotation creates ergosphere. Frame-dragging effects visible.",
        },
        {
            range: [67, 100],
            title: "Toroidal Wormhole",
            description:
                "Complete toroidal structure with central void (manifold point). Wormhole throat connects different regions of spacetime. 6D embedding visible in 3D projection.",
        },
    ];

    function createGeometry(t: number): THREE.BufferGeometry {
        const segments = 64;
        const geometry = new THREE.BufferGeometry();
        const vertices: number[] = [];
        const indices: number[] = [];
        const normals: number[] = [];

        const majorRadius = 2;
        const minorRadius = 0.8;

        for (let i = 0; i <= segments; i++) {
            const u = (i / segments) * Math.PI * 2;

            for (let j = 0; j <= segments; j++) {
                const v = (j / segments) * Math.PI * 2;
                let x: number, y: number, z: number;

                if (t < 0.5) {
                    const flatness = t * 2;
                    const radius = 2;
                    x = radius * Math.sin(v) * Math.cos(u);
                    y =
                        radius *
                        (1 - flatness * 0.3) *
                        Math.sin(v) *
                        Math.sin(u);
                    z = radius * Math.cos(v);
                } else {
                    const torusProgress = (t - 0.5) * 2;

                    const oblateX = 2 * 0.7 * Math.sin(v) * Math.cos(u);
                    const oblateY = 2 * 0.7 * Math.sin(v) * Math.sin(u);
                    const oblateZ = 2 * Math.cos(v);

                    const torusX =
                        (majorRadius + minorRadius * Math.cos(v)) * Math.cos(u);
                    const torusY =
                        (majorRadius + minorRadius * Math.cos(v)) * Math.sin(u);
                    const torusZ = minorRadius * Math.sin(v);

                    x = oblateX * (1 - torusProgress) + torusX * torusProgress;
                    y = oblateY * (1 - torusProgress) + torusY * torusProgress;
                    z = oblateZ * (1 - torusProgress) + torusZ * torusProgress;
                }

                vertices.push(x, y, z);

                const length = Math.sqrt(x * x + y * y + z * z);
                normals.push(x / length, y / length, z / length);
            }
        }

        for (let i = 0; i < segments; i++) {
            for (let j = 0; j < segments; j++) {
                const a = i * (segments + 1) + j;
                const b = a + segments + 1;

                indices.push(a, b, a + 1);
                indices.push(b, b + 1, a + 1);
            }
        }

        geometry.setAttribute(
            "position",
            new THREE.Float32BufferAttribute(vertices, 3),
        );
        geometry.setAttribute(
            "normal",
            new THREE.Float32BufferAttribute(normals, 3),
        );
        geometry.setIndex(indices);

        return geometry;
    }

    function handleSliderChange(value: number) {
        morphValue = value;
        const state = states.find(
            (s) => value >= s.range[0] && value <= s.range[1],
        );
        if (state) {
            currentStateTitle = state.title;
            currentStateDescription = state.description;
        }
    }

    onMount(() => {
        const scene = new THREE.Scene();
        scene.fog = new THREE.FogExp2(0x0a0015, 0.002);

        const camera = new THREE.PerspectiveCamera(
            60,
            canvasContainer.clientWidth / canvasContainer.clientHeight,
            0.1,
            1000,
        );
        camera.position.z = 8;

        const renderer = new THREE.WebGLRenderer({
            antialias: true,
            alpha: true,
        });
        renderer.setSize(
            canvasContainer.clientWidth,
            canvasContainer.clientHeight,
        );
        renderer.setPixelRatio(window.devicePixelRatio);
        canvasContainer.appendChild(renderer.domElement);

        const ambientLight = new THREE.AmbientLight(0x9c27b0, 0.4);
        scene.add(ambientLight);

        const pointLight1 = new THREE.PointLight(0xe1bee7, 1.2, 100);
        pointLight1.position.set(10, 10, 10);
        scene.add(pointLight1);

        const pointLight2 = new THREE.PointLight(0xba68c8, 0.8, 100);
        pointLight2.position.set(-10, -10, 5);
        scene.add(pointLight2);

        // Add directional light for better topology visibility
        const directionalLight = new THREE.DirectionalLight(0xe1bee7, 0.8);
        directionalLight.position.set(5, 3, 5);
        scene.add(directionalLight);

        let geometry = createGeometry(0);
        const material = new THREE.MeshPhongMaterial({
            color: 0x9c27b0,
            emissive: 0x4a148c,
            emissiveIntensity: 0.2,
            shininess: 150,
            specular: 0xe1bee7,
            side: THREE.DoubleSide,
            transparent: true,
            opacity: 0.75,
            reflectivity: 0.8,
        });

        let mesh = new THREE.Mesh(geometry, material);
        scene.add(mesh);

        let glowGeometry = createGeometry(0);
        const glowMaterial = new THREE.MeshBasicMaterial({
            color: 0xba68c8,
            transparent: true,
            opacity: 0.2,
            side: THREE.BackSide,
        });
        let glowMesh = new THREE.Mesh(glowGeometry, glowMaterial);
        glowMesh.scale.set(1.1, 1.1, 1.1);
        scene.add(glowMesh);

        // Add singularity/void marker
        function createSingularityGeometry(t: number): THREE.BufferGeometry {
            if (t < 0.5) {
                // Point singularity (Schwarzschild) → Ring singularity (Kerr)
                const ringProgress = t * 2; // 0 to 1
                const radius = 0.05 + ringProgress * 0.3; // Grows from point to ring
                const tube = 0.02 + ringProgress * 0.08;
                return new THREE.TorusGeometry(radius, tube, 16, 32);
            } else {
                // Ring → Manifold point (in the void)
                const pointProgress = (t - 0.5) * 2; // 0 to 1
                const radius = 0.35 - pointProgress * 0.25; // Shrinks to point
                const tube = 0.1 - pointProgress * 0.08;
                return new THREE.TorusGeometry(radius, tube, 16, 32);
            }
        }

        let singularityGeometry = createSingularityGeometry(0);
        const singularityMaterial = new THREE.MeshBasicMaterial({
            color: 0xffffff,
            transparent: true,
            opacity: 1.0,
            emissive: 0xffffff,
            emissiveIntensity: 1.0,
            depthTest: false,
        });
        let singularityMesh = new THREE.Mesh(
            singularityGeometry,
            singularityMaterial,
        );
        singularityMesh.renderOrder = 999;
        scene.add(singularityMesh);

        // Add glow around singularity
        let singularityGlowGeometry = createSingularityGeometry(0);
        const singularityGlowMaterial = new THREE.MeshBasicMaterial({
            color: 0xe1bee7,
            transparent: true,
            opacity: 0.6,
            emissive: 0xe1bee7,
            emissiveIntensity: 0.8,
            depthTest: false,
        });
        let singularityGlowMesh = new THREE.Mesh(
            singularityGlowGeometry,
            singularityGlowMaterial,
        );
        singularityGlowMesh.scale.set(1.5, 1.5, 1.5);
        singularityGlowMesh.renderOrder = 998;
        scene.add(singularityGlowMesh);

        const particlesGeometry = new THREE.BufferGeometry();
        const particlesCount = 2000;
        const positions = new Float32Array(particlesCount * 3);

        for (let i = 0; i < particlesCount * 3; i++) {
            positions[i] = (Math.random() - 0.5) * 50;
        }

        particlesGeometry.setAttribute(
            "position",
            new THREE.BufferAttribute(positions, 3),
        );
        const particlesMaterial = new THREE.PointsMaterial({
            color: 0xe1bee7,
            size: 0.05,
            transparent: true,
            opacity: 0.6,
        });

        const particles = new THREE.Points(
            particlesGeometry,
            particlesMaterial,
        );
        scene.add(particles);

        let isDragging = false;
        let previousMousePosition = { x: 0, y: 0 };

        renderer.domElement.addEventListener("mousedown", (e) => {
            isDragging = true;
            previousMousePosition = { x: e.clientX, y: e.clientY };
        });

        renderer.domElement.addEventListener("mousemove", (e) => {
            if (isDragging) {
                const deltaX = e.clientX - previousMousePosition.x;
                const deltaY = e.clientY - previousMousePosition.y;

                mesh.rotation.y += deltaX * 0.01;
                mesh.rotation.x += deltaY * 0.01;
                glowMesh.rotation.y += deltaX * 0.01;
                glowMesh.rotation.x += deltaY * 0.01;

                previousMousePosition = { x: e.clientX, y: e.clientY };
            }
        });

        renderer.domElement.addEventListener("mouseup", () => {
            isDragging = false;
        });

        renderer.domElement.addEventListener("wheel", (e) => {
            e.preventDefault();
            camera.position.z += e.deltaY * 0.01;
            camera.position.z = Math.max(3, Math.min(15, camera.position.z));
        });

        let currentMorphValue = 0;

        function animate() {
            requestAnimationFrame(animate);

            if (Math.abs(morphValue - currentMorphValue) > 0.001) {
                currentMorphValue = morphValue;

                scene.remove(mesh);
                scene.remove(glowMesh);
                scene.remove(singularityMesh);
                scene.remove(singularityGlowMesh);

                geometry.dispose();
                glowGeometry.dispose();
                singularityGeometry.dispose();
                singularityGlowGeometry.dispose();

                const savedRotation = mesh.rotation.clone();

                geometry = createGeometry(currentMorphValue / 100);
                glowGeometry = createGeometry(currentMorphValue / 100);
                singularityGeometry = createSingularityGeometry(
                    currentMorphValue / 100,
                );
                singularityGlowGeometry = createSingularityGeometry(
                    currentMorphValue / 100,
                );

                mesh = new THREE.Mesh(geometry, material);
                mesh.rotation.copy(savedRotation);
                scene.add(mesh);

                glowMesh = new THREE.Mesh(glowGeometry, glowMaterial);
                glowMesh.scale.set(1.1, 1.1, 1.1);
                glowMesh.rotation.copy(savedRotation);
                scene.add(glowMesh);

                singularityMesh = new THREE.Mesh(
                    singularityGeometry,
                    singularityMaterial,
                );
                scene.add(singularityMesh);

                singularityGlowMesh = new THREE.Mesh(
                    singularityGlowGeometry,
                    singularityGlowMaterial,
                );
                singularityGlowMesh.scale.set(1.5, 1.5, 1.5);
                scene.add(singularityGlowMesh);
            }

            if (!isDragging) {
                mesh.rotation.y += 0.002;
                glowMesh.rotation.y += 0.002;
            }

            particles.rotation.y += 0.0005;

            renderer.render(scene, camera);
        }

        animate();

        const handleResize = () => {
            camera.aspect =
                canvasContainer.clientWidth / canvasContainer.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(
                canvasContainer.clientWidth,
                canvasContainer.clientHeight,
            );
        };

        window.addEventListener("resize", handleResize);

        return () => {
            window.removeEventListener("resize", handleResize);
            renderer.dispose();
            geometry.dispose();
            glowGeometry.dispose();
            singularityGeometry.dispose();
            singularityGlowGeometry.dispose();
            particlesGeometry.dispose();
            material.dispose();
            glowMaterial.dispose();
            singularityMaterial.dispose();
            singularityGlowMaterial.dispose();
            particlesMaterial.dispose();
        };
    });
</script>

<div class="bagel-flow-container">
    <div class="canvas-wrapper" bind:this={canvasContainer}></div>

    <div class="controls">
        <div class="slider-container">
            <div class="slider-label">
                <span>Schwarzschild</span>
                <span class="current-state">Rotating Black Hole</span>
                <span>Everything Bagel</span>
            </div>
            <input
                type="range"
                min="0"
                max="100"
                value={morphValue}
                oninput={(e) =>
                    handleSliderChange(
                        Number((e.target as HTMLInputElement).value),
                    )}
                step="1"
            />
        </div>
        <div class="info-box">
            <h3>{currentStateTitle}</h3>
            <p>{currentStateDescription}</p>
        </div>
    </div>

    <div class="instructions">
        <h4>Controls</h4>
        <ul>
            <li>Drag to rotate</li>
            <li>Scroll to zoom</li>
            <li>Slide to transform</li>
        </ul>
    </div>
</div>

<style>
    .bagel-flow-container {
        width: 100%;
        height: calc(100vh - 80px);
        position: relative;
    }

    .canvas-wrapper {
        width: 100%;
        height: 100%;
    }

    .controls {
        position: absolute;
        bottom: 40px;
        left: 50%;
        transform: translateX(-50%);
        background: rgba(20, 10, 40, 0.85);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 20px;
        padding: 30px 50px;
        box-shadow: 0 10px 40px rgba(138, 43, 226, 0.3);
        min-width: 600px;
    }

    .slider-container {
        margin-bottom: 20px;
    }

    .slider-label {
        display: flex;
        justify-content: space-between;
        margin-bottom: 15px;
        font-size: 14px;
        font-weight: 600;
        letter-spacing: 0.5px;
        color: #b794f6;
    }

    .current-state {
        color: #e1bee7;
    }

    input[type="range"] {
        width: 100%;
        height: 8px;
        border-radius: 4px;
        background: linear-gradient(
            90deg,
            #4a148c 0%,
            #7b1fa2 50%,
            #9c27b0 100%
        );
        outline: none;
        -webkit-appearance: none;
    }

    input[type="range"]::-webkit-slider-thumb {
        -webkit-appearance: none;
        appearance: none;
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: linear-gradient(135deg, #e1bee7, #ba68c8);
        cursor: pointer;
        box-shadow: 0 0 20px rgba(186, 104, 200, 0.6);
        transition: all 0.2s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
        transform: scale(1.2);
        box-shadow: 0 0 30px rgba(186, 104, 200, 0.9);
    }

    input[type="range"]::-moz-range-thumb {
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: linear-gradient(135deg, #e1bee7, #ba68c8);
        cursor: pointer;
        border: none;
        box-shadow: 0 0 20px rgba(186, 104, 200, 0.6);
    }

    .info-box {
        background: rgba(30, 15, 50, 0.6);
        border-left: 3px solid #9c27b0;
        padding: 15px 20px;
        border-radius: 8px;
        font-size: 14px;
        line-height: 1.6;
        min-height: 85px;
    }

    .info-box h3 {
        color: #e1bee7;
        margin-bottom: 8px;
        font-size: 16px;
        font-weight: 700;
    }

    .info-box p {
        color: #c5a3e0;
        margin: 0;
    }

    .instructions {
        position: absolute;
        top: 40px;
        right: 40px;
        background: rgba(20, 10, 40, 0.85);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 15px;
        padding: 20px;
        max-width: 250px;
        font-size: 13px;
        line-height: 1.8;
    }

    .instructions h4 {
        color: #e1bee7;
        margin-bottom: 10px;
        font-size: 14px;
    }

    .instructions ul {
        list-style: none;
        padding: 0;
    }

    .instructions li {
        margin-bottom: 8px;
        color: #c5a3e0;
    }

    .instructions li::before {
        content: "→ ";
        color: #9c27b0;
        font-weight: bold;
    }
</style>
