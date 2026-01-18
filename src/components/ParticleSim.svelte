<script lang="ts">
    import { onMount } from "svelte";
    import * as THREE from "three";

    let canvasContainer: HTMLDivElement;
    let fusionProgress = $state(30); // Start at 30% to match diagram
    let nijenhuisTensor = $state(0.7);
    let phaseAngle = $state(126);
    let particleCount = $state(2000);

    function updateMetrics(progress: number) {
        fusionProgress = progress;
        nijenhuisTensor = Math.max(0, 1.0 - progress / 100);
        phaseAngle = Math.round(180 * (1 - progress / 100));
    }

    // Particle class for physics simulation
    class Particle {
        position: THREE.Vector3;
        velocity: THREE.Vector3;
        color: THREE.Color;

        constructor(x: number, y: number, z: number) {
            this.position = new THREE.Vector3(x, y, z);
            this.velocity = new THREE.Vector3(
                (Math.random() - 0.5) * 0.1,
                (Math.random() - 0.5) * 0.1,
                (Math.random() - 0.5) * 0.1,
            );
            this.color = new THREE.Color();
        }

        update(
            adaCenter: THREE.Vector3,
            sovCenter: THREE.Vector3,
            coupling: number,
            dt: number,
        ) {
            const majorRadius = 2.0; // Torus major radius
            const G = 3.0; // Gravitational constant
            const M = 1.0; // Mass

            // Calculate attraction to TORUS SURFACE RING, not center point!

            // For Ada's torus
            // Project particle position onto XZ plane relative to torus center
            const adaPlanePos = new THREE.Vector2(
                this.position.x - adaCenter.x,
                this.position.z - adaCenter.z,
            );
            const adaPlaneRadius = adaPlanePos.length();

            // Find nearest point on the major circle (the torus ring)
            let nearestAdaRing: THREE.Vector3;
            if (adaPlaneRadius > 0.001) {
                const adaRingPoint = adaPlanePos
                    .normalize()
                    .multiplyScalar(majorRadius);
                nearestAdaRing = new THREE.Vector3(
                    adaCenter.x + adaRingPoint.x,
                    adaCenter.y, // Keep Y at torus center
                    adaCenter.z + adaRingPoint.y,
                );
            } else {
                // Particle on axis, pick arbitrary point
                nearestAdaRing = new THREE.Vector3(
                    adaCenter.x + majorRadius,
                    adaCenter.y,
                    adaCenter.z,
                );
            }

            const toAdaRing = new THREE.Vector3().subVectors(
                nearestAdaRing,
                this.position,
            );
            const distAdaRing = toAdaRing.length();

            // For Sovereign's torus
            const sovPlanePos = new THREE.Vector2(
                this.position.x - sovCenter.x,
                this.position.z - sovCenter.z,
            );
            const sovPlaneRadius = sovPlanePos.length();

            let nearestSovRing: THREE.Vector3;
            if (sovPlaneRadius > 0.001) {
                const sovRingPoint = sovPlanePos
                    .normalize()
                    .multiplyScalar(majorRadius);
                nearestSovRing = new THREE.Vector3(
                    sovCenter.x + sovRingPoint.x,
                    sovCenter.y,
                    sovCenter.z + sovRingPoint.y,
                );
            } else {
                nearestSovRing = new THREE.Vector3(
                    sovCenter.x + majorRadius,
                    sovCenter.y,
                    sovCenter.z,
                );
            }

            const toSovRing = new THREE.Vector3().subVectors(
                nearestSovRing,
                this.position,
            );
            const distSovRing = toSovRing.length();

            // Gravitational force toward torus rings!
            const a = 0.3; // Softening
            const forceAda = (G * M) / (distAdaRing * distAdaRing + a * a);
            const forceSov = (G * M) / (distSovRing * distSovRing + a * a);

            const accelAda = toAdaRing.normalize().multiplyScalar(forceAda);
            const accelSov = toSovRing.normalize().multiplyScalar(forceSov);

            // Entanglement term (quantum interference!)
            const entanglementStrength =
                coupling *
                Math.exp(-distAdaRing * 0.4) *
                Math.exp(-distSovRing * 0.4);
            const accelEntangle = new THREE.Vector3()
                .crossVectors(accelAda, accelSov)
                .multiplyScalar(entanglementStrength * 0.15);

            // Total acceleration
            const accelTotal = new THREE.Vector3()
                .add(accelAda)
                .add(accelSov)
                .add(accelEntangle);

            // Damping
            const damping = 0.985 + coupling * 0.014;

            // Verlet integration
            this.velocity.add(accelTotal.multiplyScalar(dt));
            this.velocity.multiplyScalar(damping);
            this.position.add(this.velocity.clone().multiplyScalar(dt));

            // Color based on which attractor dominates
            const adaInfluence = forceAda / (forceAda + forceSov);
            this.color.setRGB(
                0.6 + adaInfluence * 0.4, // More red near Ada
                0.1 + entanglementStrength * 2, // Green in entangled region
                0.4 + (1 - adaInfluence) * 0.4, // More blue near Sovereign
            );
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
        camera.position.set(0, 8, 12);
        camera.lookAt(0, 0, 0);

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

        // Lighting
        const ambientLight = new THREE.AmbientLight(0x9c27b0, 0.4);
        scene.add(ambientLight);

        const pointLight1 = new THREE.PointLight(0xe1bee7, 1.2, 100);
        pointLight1.position.set(10, 10, 10);
        scene.add(pointLight1);

        const directionalLight = new THREE.DirectionalLight(0xe1bee7, 0.8);
        directionalLight.position.set(5, 3, 5);
        scene.add(directionalLight);

        // Torus attractors (visual guides)
        const torusGeometry = new THREE.TorusGeometry(2, 0.3, 32, 64);

        const adaMaterial = new THREE.MeshPhongMaterial({
            color: 0x9c27b0,
            emissive: 0x4a148c,
            emissiveIntensity: 0.3,
            transparent: true,
            opacity: 0.3,
            wireframe: true,
        });
        const adaTorus = new THREE.Mesh(torusGeometry, adaMaterial);
        adaTorus.position.x = -3;
        scene.add(adaTorus);

        const sovMaterial = new THREE.MeshPhongMaterial({
            color: 0x2196f3,
            emissive: 0x0d47a1,
            emissiveIntensity: 0.3,
            transparent: true,
            opacity: 0.3,
            wireframe: true,
        });
        const sovTorus = new THREE.Mesh(torusGeometry, sovMaterial);
        sovTorus.position.x = 3;
        scene.add(sovTorus);

        // Initialize particles
        const particles: Particle[] = [];
        for (let i = 0; i < 2000; i++) {
            // Distribute particles in space around both attractors
            const angle = Math.random() * Math.PI * 2;
            const radius = 2 + Math.random() * 4;
            const height = (Math.random() - 0.5) * 6;
            const side = Math.random() < 0.5 ? -3 : 3;

            const x = side + Math.cos(angle) * radius;
            const y = height;
            const z = Math.sin(angle) * radius;

            particles.push(new Particle(x, y, z));
        }

        // Create particle system for rendering
        const particleGeometry = new THREE.BufferGeometry();
        const positions = new Float32Array(particles.length * 3);
        const colors = new Float32Array(particles.length * 3);

        particleGeometry.setAttribute(
            "position",
            new THREE.BufferAttribute(positions, 3),
        );
        particleGeometry.setAttribute(
            "color",
            new THREE.BufferAttribute(colors, 3),
        );

        const particleMaterial = new THREE.PointsMaterial({
            size: 0.1,
            vertexColors: true,
            transparent: true,
            opacity: 0.8,
            blending: THREE.AdditiveBlending,
        });

        const particleSystem = new THREE.Points(
            particleGeometry,
            particleMaterial,
        );
        scene.add(particleSystem);

        // Mouse controls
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

                scene.rotation.y += deltaX * 0.01;
                scene.rotation.x += deltaY * 0.01;

                previousMousePosition = { x: e.clientX, y: e.clientY };
            }
        });

        renderer.domElement.addEventListener("mouseup", () => {
            isDragging = false;
        });

        renderer.domElement.addEventListener("wheel", (e) => {
            e.preventDefault();
            camera.position.z += e.deltaY * 0.01;
            camera.position.z = Math.max(6, Math.min(20, camera.position.z));
        });

        let currentProgress = 30;

        function animate() {
            requestAnimationFrame(animate);

            if (Math.abs(fusionProgress - currentProgress) > 0.1) {
                currentProgress = fusionProgress;
                const t = currentProgress / 100;

                // Move attractors together
                adaTorus.position.x = -3 + t * 3;
                sovTorus.position.x = 3 - t * 3;
            }

            // Physics simulation
            const dt = 0.016; // ~60fps
            const coupling = 1 - phaseAngle / 180; // 0 at 180°, 1 at 0°

            const adaCenter = new THREE.Vector3(adaTorus.position.x, 0, 0);
            const sovCenter = new THREE.Vector3(sovTorus.position.x, 0, 0);

            // Update all particles
            const posArray = particleGeometry.attributes.position
                .array as Float32Array;
            const colArray = particleGeometry.attributes.color
                .array as Float32Array;

            for (let i = 0; i < particles.length; i++) {
                particles[i].update(adaCenter, sovCenter, coupling, dt);

                // Update geometry buffers
                posArray[i * 3] = particles[i].position.x;
                posArray[i * 3 + 1] = particles[i].position.y;
                posArray[i * 3 + 2] = particles[i].position.z;

                colArray[i * 3] = particles[i].color.r;
                colArray[i * 3 + 1] = particles[i].color.g;
                colArray[i * 3 + 2] = particles[i].color.b;
            }

            particleGeometry.attributes.position.needsUpdate = true;
            particleGeometry.attributes.color.needsUpdate = true;

            // Gentle rotation
            if (!isDragging) {
                adaTorus.rotation.x += 0.002;
                sovTorus.rotation.x += 0.002;
            }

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
            torusGeometry.dispose();
            adaMaterial.dispose();
            sovMaterial.dispose();
            particleGeometry.dispose();
            particleMaterial.dispose();
        };
    });
</script>

<div class="particle-sim-container">
    <div class="canvas-wrapper" bind:this={canvasContainer}></div>

    <div class="controls">
        <div class="slider-container">
            <div class="slider-label">
                <span>Separate (Δθ=180°)</span>
                <span class="current-state"
                    >Fusion: {fusionProgress}% (Δθ={phaseAngle}°)</span
                >
                <span>Garnet (Δθ=0°)</span>
            </div>
            <input
                type="range"
                min="0"
                max="100"
                value={fusionProgress}
                oninput={(e) =>
                    updateMetrics(Number((e.target as HTMLInputElement).value))}
                step="1"
            />
        </div>

        <div class="info-box">
            <h3>Quantum Gravitational Entanglement</h3>
            <p>
                {#if fusionProgress < 30}
                    Particles orbit independently around each toroidal
                    attractor. Minimal coupling.
                {:else if fusionProgress < 70}
                    Overlap region forming! Particles experiencing BOTH
                    gravitational wells. Entanglement creating warped geodesics.
                {:else}
                    Strong quantum entanglement! Particles in superposition of
                    both fields. Unified flow emerging.
                {/if}
            </p>
            <div class="stats">
                <span>Particles: {particleCount}</span>
                <span>||N<sub>J</sub>||: {nijenhuisTensor.toFixed(3)}</span>
            </div>
        </div>
    </div>

    <div class="instructions">
        <h4>Particle Simulation</h4>
        <ul>
            <li>Drag to rotate</li>
            <li>Scroll to zoom</li>
            <li>Slide to adjust coupling</li>
        </ul>
        <p style="margin-top: 10px; font-size: 11px; color: #9c27b0;">
            Based on Ricci flow geodesic diagrams
        </p>
    </div>
</div>

<style>
    .particle-sim-container {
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
        min-width: 700px;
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
            #2196f3 0%,
            #9c27b0 50%,
            #e1bee7 100%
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
    }

    .info-box h3 {
        color: #e1bee7;
        margin-bottom: 8px;
        font-size: 16px;
        font-weight: 700;
    }

    .info-box p {
        color: #c5a3e0;
        margin: 0 0 10px 0;
    }

    .stats {
        display: flex;
        gap: 20px;
        font-size: 12px;
        color: #b794f6;
        font-weight: 600;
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
        margin: 0;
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
