local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Debris = game:GetService("Debris")

local character = script.Parent
local emitter = character:WaitForChild("CockroachEmitter")
local roach = ReplicatedStorage:WaitForChild("Cockroach")

local humanoid = character:WaitForChild("Humanoid")

-- Toca uma animação (substitua pelo ID da sua)
local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://SEU_ID_DA_ANIMACAO"

local track = humanoid:LoadAnimation(animation)
track:Play()

task.wait(0.8)

-- Cria as baratas
for i = 1, 40 do
	local bug = roach:Clone()
	bug.Parent = workspace
	bug.CFrame = emitter.WorldCFrame

	local velocity = Instance.new("BodyVelocity")
	velocity.MaxForce = Vector3.new(10000, 10000, 10000)
	velocity.Velocity = Vector3.new(
		math.random(-20, 20),
		math.random(2, 6),
		math.random(-20, 20)
	)

	velocity.Parent = bug

	Debris:AddItem(velocity, 0.2)
	Debris:AddItem(bug, 20)

	task.wait(0.03)
end